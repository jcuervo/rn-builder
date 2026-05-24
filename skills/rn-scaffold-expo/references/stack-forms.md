# Stack: Forms

## Overview

Forms handle controlled input, validation, error display, and submission. Every option below ultimately calls `TextInput.onChangeText` — the difference is form state, validation API, and DX.

## Menu

| Option | One-line trade-off | Subpath |
|---|---|---|
| **React Hook Form + Zod** (Recommended) | Uncontrolled-style API, schema-driven, derives types from validation | `react-hook-form` + `zod` + `@hookform/resolvers` |
| Formik + Yup | Older but battle-tested, slightly heavier API | `formik` + `yup` |
| TanStack Form | Newer, type-first, headless | `@tanstack/react-form` |

## Decision Flow

```
Want schema-as-source-of-truth and TS types derived from validation?
   ├─ Yes → React Hook Form + Zod
   └─ No → continue

Joining a project already on Formik?
   ├─ Yes → stay on Formik
   └─ No → continue

Want the newest, most type-first headless API?
   ├─ Yes → TanStack Form
   └─ No → React Hook Form + Zod

Trivial single-input form (search box, toggle)?
   └─ Plain useState — don't pull in a form lib

When in doubt → React Hook Form + Zod.
```

---

## Option A — React Hook Form + Zod (Recommended)

### Install

```bash
npx expo install react-hook-form zod @hookform/resolvers
```

### Quick Pattern

```tsx
import { useForm, Controller } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { TextInput, Text, Pressable } from 'react-native';

const SignInSchema = z.object({
  email: z.string().email('Enter a valid email'),
  password: z.string().min(8, 'At least 8 characters'),
});

type SignInForm = z.infer<typeof SignInSchema>;

export function SignInForm({ onSubmit }: { onSubmit: (data: SignInForm) => Promise<void> }) {
  const { control, handleSubmit, formState: { errors, isSubmitting } } =
    useForm<SignInForm>({
      resolver: zodResolver(SignInSchema),
      defaultValues: { email: '', password: '' },
    });

  return (
    <>
      <Controller
        control={control}
        name="email"
        render={({ field: { value, onChange, onBlur } }) => (
          <TextInput
            value={value}
            onChangeText={onChange}
            onBlur={onBlur}
            keyboardType="email-address"
            autoCapitalize="none"
            accessibilityLabel="Email"
          />
        )}
      />
      {errors.email && <Text>{errors.email.message}</Text>}

      <Controller
        control={control}
        name="password"
        render={({ field: { value, onChange, onBlur } }) => (
          <TextInput
            value={value}
            onChangeText={onChange}
            onBlur={onBlur}
            secureTextEntry
            accessibilityLabel="Password"
          />
        )}
      />
      {errors.password && <Text>{errors.password.message}</Text>}

      <Pressable onPress={handleSubmit(onSubmit)} disabled={isSubmitting}>
        <Text>Sign in</Text>
      </Pressable>
    </>
  );
}
```

### When to pick RHF + Zod

- Default for new projects
- Want one schema to validate forms and API responses (Zod is the same lib)
- Care about minimal re-renders (RHF subscribes per field via `Controller`)

### When NOT to pick RHF + Zod

- Joining a Formik codebase
- Single-input "search" with no validation → `useState`

### Deep Dive

**Schema co-location** — keep schemas in the feature folder:

```
src/features/auth/
├── schema.ts         # SignInSchema, SignUpSchema, ChangePasswordSchema
├── api.ts            # Mutations that consume those schemas
└── components/
    └── SignInForm.tsx
```

The API client also uses the schema to validate responses — see [stack-data.md](stack-data.md).

**Async validation**:

```ts
const SignUpSchema = z.object({
  username: z.string().min(3).refine(
    async (u) => await isUsernameAvailable(u),
    { message: 'Username taken' },
  ),
});
```

Use `useForm({ mode: 'onBlur' })` to avoid re-querying per keystroke.

**Cross-field validation**:

```ts
const ChangePasswordSchema = z.object({
  password: z.string().min(8),
  confirm: z.string(),
}).refine((d) => d.password === d.confirm, {
  message: 'Passwords do not match',
  path: ['confirm'],
});
```

**Keyboard handling**:

```tsx
import { KeyboardAvoidingView, Platform, ScrollView } from 'react-native';

<KeyboardAvoidingView
  behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
  className="flex-1"
>
  <ScrollView keyboardShouldPersistTaps="handled">
    {/* form */}
  </ScrollView>
</KeyboardAvoidingView>
```

### Common Pitfalls (RHF + Zod)

- **Forgetting `defaultValues`** — RHF treats uninitialized fields as uncontrolled; React warns.
- **Using `register`** — web-only. Always `Controller` in RN.
- **Validating on every keystroke** — laggy on long forms. Use `mode: 'onBlur'` or `mode: 'onTouched'`.
- **Reading `formState` in the parent** — re-renders the entire form on every change. Read inside field components or via `useFormState`.

---

## Option B — Formik + Yup

### Install

```bash
npx expo install formik yup
```

### Quick Pattern

```tsx
import { Formik } from 'formik';
import * as Yup from 'yup';
import { TextInput, Text, Pressable } from 'react-native';

const SignInSchema = Yup.object({
  email: Yup.string().email('Enter a valid email').required('Required'),
  password: Yup.string().min(8, 'At least 8 characters').required('Required'),
});

export function SignInForm({ onSubmit }) {
  return (
    <Formik
      initialValues={{ email: '', password: '' }}
      validationSchema={SignInSchema}
      onSubmit={onSubmit}
    >
      {({ handleChange, handleBlur, handleSubmit, values, errors, isSubmitting }) => (
        <>
          <TextInput
            value={values.email}
            onChangeText={handleChange('email')}
            onBlur={handleBlur('email')}
            keyboardType="email-address"
            autoCapitalize="none"
            accessibilityLabel="Email"
          />
          {errors.email && <Text>{errors.email}</Text>}

          <TextInput
            value={values.password}
            onChangeText={handleChange('password')}
            onBlur={handleBlur('password')}
            secureTextEntry
            accessibilityLabel="Password"
          />
          {errors.password && <Text>{errors.password}</Text>}

          <Pressable onPress={() => handleSubmit()} disabled={isSubmitting}>
            <Text>Sign in</Text>
          </Pressable>
        </>
      )}
    </Formik>
  );
}
```

### When to pick Formik

- Existing project on Formik
- Team prefers render-props pattern

### When NOT to pick Formik

- New project (RHF is better today)
- Care about minimizing re-renders (Formik re-renders the whole form on field change)

### Deep Dive

**Schema in the feature folder** — same pattern as RHF, just Yup instead of Zod.

**Yup vs Zod** — Yup is older, more libraries support it directly. Zod has better TypeScript inference. If you're picking new, prefer Zod.

### Common Pitfalls (Formik)

- **Whole-form re-renders** — every keystroke renders every field. Mitigate with `<Field>` + `<FastField>`.
- **Yup type inference is weaker** than Zod — manual type annotations more common.
- **Async submit not awaited** — `handleSubmit` returns void unless you use `submitForm` directly.

---

## Option C — TanStack Form

### Install

```bash
npx expo install @tanstack/react-form
npm i zod  # optional, for schema validation
```

### Quick Pattern

```tsx
import { useForm } from '@tanstack/react-form';
import { z } from 'zod';
import { TextInput, Text, Pressable } from 'react-native';

export function SignInForm({ onSubmit }) {
  const form = useForm({
    defaultValues: { email: '', password: '' },
    onSubmit: async ({ value }) => onSubmit(value),
  });

  return (
    <form.Provider>
      <form.Field
        name="email"
        validators={{
          onBlur: z.string().email('Enter a valid email'),
        }}
        children={(field) => (
          <>
            <TextInput
              value={field.state.value}
              onChangeText={field.handleChange}
              onBlur={field.handleBlur}
              keyboardType="email-address"
              autoCapitalize="none"
              accessibilityLabel="Email"
            />
            {field.state.meta.errors.length > 0 && (
              <Text>{field.state.meta.errors.join(', ')}</Text>
            )}
          </>
        )}
      />

      <form.Field
        name="password"
        validators={{ onBlur: z.string().min(8) }}
        children={(field) => (
          <>
            <TextInput
              value={field.state.value}
              onChangeText={field.handleChange}
              onBlur={field.handleBlur}
              secureTextEntry
              accessibilityLabel="Password"
            />
            {field.state.meta.errors.length > 0 && (
              <Text>{field.state.meta.errors.join(', ')}</Text>
            )}
          </>
        )}
      />

      <Pressable onPress={() => form.handleSubmit()}>
        <Text>Sign in</Text>
      </Pressable>
    </form.Provider>
  );
}
```

### When to pick TanStack Form

- Want headless, type-first design
- Comfortable with TanStack's family of libs (Query, Table, Router, Form)
- Want validator-per-event (onChange, onBlur, onSubmit) without one big schema

### When NOT to pick TanStack Form

- Want schema-as-source-of-truth (RHF + Zod is cleaner for this)
- Team unfamiliar with TanStack's APIs

### Deep Dive

TanStack Form is newer than RHF. Its model splits validators per event (onChange, onBlur, onSubmit) and per field, which is more flexible than RHF's resolver pattern but more verbose.

### Common Pitfalls (TanStack Form)

- **Render props verbosity** — many small subscribers per field.
- **Library still maturing** — fewer Stack Overflow answers, more reading official docs.

---

## Cross-Option Notes

- **All work with Zod or Yup** — Zod has stronger TS inference; Yup has broader adoption.
- **All require `Controller`-style or render-prop wrapping in RN** — `register` patterns from web don't work because `TextInput` doesn't have a `ref` API compatible with HTML inputs.
- **Switching is per-form**, not big-bang. Migrate one form at a time.
- **Keyboard handling** is library-independent — always wrap in `KeyboardAvoidingView` regardless of pick.
