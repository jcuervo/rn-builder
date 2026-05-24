# Component Test Patterns

## Quick Pattern

```tsx
// src/features/auth/components/__tests__/SignInForm.test.tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react-native';
import { SignInForm } from '../SignInForm';

describe('<SignInForm />', () => {
  it('shows validation error for invalid email', async () => {
    render(<SignInForm onSubmit={jest.fn()} />);

    fireEvent.changeText(screen.getByLabelText('Email'), 'not-an-email');
    fireEvent.press(screen.getByRole('button', { name: 'Sign in' }));

    expect(await screen.findByText('Enter a valid email')).toBeVisible();
  });

  it('calls onSubmit with valid input', async () => {
    const onSubmit = jest.fn();
    render(<SignInForm onSubmit={onSubmit} />);

    fireEvent.changeText(screen.getByLabelText('Email'), 'user@example.com');
    fireEvent.changeText(screen.getByLabelText('Password'), 'longenough');
    fireEvent.press(screen.getByRole('button', { name: 'Sign in' }));

    await waitFor(() => expect(onSubmit).toHaveBeenCalledWith({
      email: 'user@example.com',
      password: 'longenough',
    }));
  });
});
```

## Default Choice

- Query by accessibility (`getByRole`, `getByLabelText`, `getByText`) — **never** by test ID unless nothing else fits.
- Use `screen.*` queries, not destructured `render` output. Less ceremony, consistent style.
- Use `findBy*` for async appearance, `queryBy*` for "should not be there", `getBy*` for synchronous "must be there".
- Wrap providers in a custom `render` helper to keep tests clean.

## Custom Render Helper

`src/test/render.tsx`:

```tsx
import { render, RenderOptions } from '@testing-library/react-native';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ReactElement, ReactNode } from 'react';

function makeQueryClient() {
  return new QueryClient({
    defaultOptions: { queries: { retry: false, gcTime: 0 } },
  });
}

function AllProviders({ children }: { children: ReactNode }) {
  const queryClient = makeQueryClient();
  return (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  );
}

export function renderWithProviders(
  ui: ReactElement,
  options?: Omit<RenderOptions, 'wrapper'>,
) {
  return render(ui, { wrapper: AllProviders, ...options });
}

export * from '@testing-library/react-native';
```

In tests:

```tsx
import { renderWithProviders, screen } from '@/test/render';
```

## When to Deviate

| Condition | Adjustment |
|---|---|
| Test needs router context | Add Expo Router test helpers (mock `useRouter`, `useSegments`) in the wrapper. |
| Test needs auth state | Pre-populate the Zustand store before render. |
| Component imports from a native module | See [mocking-native-modules.md](mocking-native-modules.md). |

## Deep Dive

### Why accessibility-first queries

If your test can find the button via `getByRole('button', { name: 'Sign in' })`, then VoiceOver / TalkBack can too. Accessibility queries are a free a11y audit per test.

If a query fails because there's no accessible label, the fix is to add one to the component — not to add a test ID.

### Async queries

```tsx
// Element appears after a network call:
const item = await screen.findByText('Loaded');

// Element should NOT appear:
expect(screen.queryByText('Error')).toBeNull();

// Element is present synchronously:
const button = screen.getByRole('button', { name: 'Submit' });
```

### Firing events

```tsx
fireEvent.changeText(input, 'hello');       // TextInput
fireEvent.press(button);                    // Pressable, Button, TouchableOpacity
fireEvent(view, 'onLayout', { nativeEvent: { layout: { width: 100, height: 100 } } });
```

For complex gestures, mock at a higher level — Gesture Handler doesn't run in Jest.

### Testing hooks in isolation

```tsx
import { renderHook, act } from '@testing-library/react-native';
import { useAuthStore } from '../store';

test('signIn updates state', () => {
  const { result } = renderHook(() => useAuthStore());

  act(() => { result.current.signIn('user-123'); });

  expect(result.current.isSignedIn).toBe(true);
  expect(result.current.userId).toBe('user-123');
});
```

### Testing TanStack Query hooks

```tsx
import { useProductsQuery } from '../api';
import { renderHook, waitFor } from '@testing-library/react-native';
import { server } from '@/test/msw/server';
import { rest } from 'msw';

test('returns products on success', async () => {
  server.use(
    rest.get('/products', (_, res, ctx) => res(ctx.json([{ id: '1', title: 'A' }]))),
  );

  const { result } = renderHook(() => useProductsQuery(), {
    wrapper: AllProviders,
  });

  await waitFor(() => expect(result.current.isSuccess).toBe(true));
  expect(result.current.data).toEqual([{ id: '1', title: 'A' }]);
});
```

Use [MSW](https://mswjs.io/) for HTTP mocking — it intercepts at the network layer, so the same mock works in Jest, RNTL, and Maestro setups.

## Common Pitfalls

- **Querying by test ID by default** — defeats the a11y benefit. Use roles, labels, text.
- **Asserting on style props** — brittle and meaningless. Test behavior, not styles.
- **`act()` warnings ignored** — they signal a state update outside `act`. Find it and wrap it; warnings become errors eventually.
- **`fireEvent.press` on a `View`** — silently does nothing. Press needs `Pressable`/`TouchableOpacity`/`Button`.
- **Sharing a QueryClient across tests** — caches leak between tests. Create a fresh one in the wrapper.
