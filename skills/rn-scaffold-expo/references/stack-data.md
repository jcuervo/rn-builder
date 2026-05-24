# Stack: Server Data

## Overview

Server data = data that comes from an API and needs caching, deduping, stale-while-revalidate, and background refetch. (Client state goes in [stack-state.md](stack-state.md).)

## Menu

| Option | One-line trade-off | Subpath |
|---|---|---|
| **TanStack Query v5** (Recommended) | Most popular, batteries-included, first-class RN support, large ecosystem | `@tanstack/react-query` |
| SWR | Smaller API, faster to learn, Vercel-maintained | `swr` |
| Apollo Client | GraphQL-native, normalized cache, mutation updates | `@apollo/client` |
| RTK Query | Bundled with Redux Toolkit, fits if you already picked RTK | `@reduxjs/toolkit/query/react` |

## Decision Flow

```
Are you using GraphQL?
   ├─ Yes → Apollo Client (normalized cache fits GraphQL well)
   └─ No → continue

Did you pick Redux Toolkit for state?
   ├─ Yes → RTK Query (one cache system, not two)
   └─ No → continue

Need maximum simplicity, REST or fetch?
   ├─ Yes → SWR (smaller API surface)
   └─ No → TanStack Query

When in doubt → TanStack Query.
```

---

## Option A — TanStack Query v5 (Recommended)

### Install

```bash
npx expo install @tanstack/react-query @react-native-community/netinfo
```

### Quick Pattern

`src/lib/queryClient.ts`:

```ts
import { QueryClient, focusManager, onlineManager } from '@tanstack/react-query';
import { AppState, type AppStateStatus } from 'react-native';
import NetInfo from '@react-native-community/netinfo';

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      retry: 2,
      staleTime: 30_000,
      gcTime: 5 * 60_000,
      refetchOnWindowFocus: true,
    },
  },
});

AppState.addEventListener('change', (status: AppStateStatus) => {
  focusManager.setFocused(status === 'active');
});

onlineManager.setEventListener((setOnline) =>
  NetInfo.addEventListener((state) => setOnline(!!state.isConnected)),
);
```

Provider in root layout:

```tsx
import { QueryClientProvider } from '@tanstack/react-query';
import { queryClient } from '@/lib/queryClient';

<QueryClientProvider client={queryClient}>
  <Stack />
</QueryClientProvider>
```

Per-feature hook:

```ts
// src/features/products/api.ts
import { useQuery } from '@tanstack/react-query';
import { apiClient } from '@/services/apiClient';
import { z } from 'zod';

const Product = z.object({ id: z.string(), title: z.string(), priceCents: z.number() });
const ProductsResponse = z.array(Product);
export type Product = z.infer<typeof Product>;

export function useProductsQuery() {
  return useQuery({
    queryKey: ['products'],
    queryFn: async () => {
      const res = await apiClient.get('/products');
      return ProductsResponse.parse(res.data);  // runtime validate
    },
  });
}
```

Mutations:

```ts
import { useMutation, useQueryClient } from '@tanstack/react-query';

export function useCreateProductMutation() {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: (input: CreateProductInput) =>
      apiClient.post('/products', input).then((r) => r.data),
    onSuccess: () => qc.invalidateQueries({ queryKey: ['products'] }),
  });
}
```

### When to pick TanStack Query

- Default unless GraphQL or RTK
- Need offline persistence (`@tanstack/query-async-storage-persister` or MMKV adapter)
- Want the largest ecosystem of patterns and integrations

### When NOT to pick TanStack Query

- GraphQL stack with normalized-cache needs → Apollo
- Already on Redux Toolkit → RTK Query
- Tiny app, one or two endpoints, no cache needs → plain `fetch` + `useState`

### Deep Dive

**Query keys** are hierarchical arrays — invalidate at any level:

```ts
queryKey: ['products']                       // all products
queryKey: ['products', productId]            // one product
queryKey: ['products', productId, 'reviews'] // reviews for one product

qc.invalidateQueries({ queryKey: ['products'] }); // invalidates all three
```

**Offline persistence**:

```bash
npx expo install @tanstack/react-query-persist-client @tanstack/query-async-storage-persister
```

```ts
import { persistQueryClient } from '@tanstack/react-query-persist-client';
import { createAsyncStoragePersister } from '@tanstack/query-async-storage-persister';
import AsyncStorage from '@react-native-async-storage/async-storage';

persistQueryClient({
  queryClient,
  persister: createAsyncStoragePersister({ storage: AsyncStorage }),
});
```

Or use an MMKV adapter for faster reads.

**Infinite queries**:

```ts
import { useInfiniteQuery } from '@tanstack/react-query';

const q = useInfiniteQuery({
  queryKey: ['products'],
  queryFn: ({ pageParam = 0 }) => fetchProducts(pageParam),
  initialPageParam: 0,
  getNextPageParam: (last) => last.nextPage,
});
```

### Common Pitfalls (TanStack Query)

- **Skipping `focusManager` / `onlineManager` setup** — refetch-on-focus and offline behavior don't work on RN out of the box.
- **No Zod parse in `queryFn`** — types lie when the API drifts.
- **`staleTime: 0`** — network round trip on every mount. Default to > 0.
- **Mixing query state with Zustand** — duplicates the cache. Read with `useQueryClient().getQueryData()` instead.
- **Querying inside `renderItem`** — hits the cache per row but still triggers re-renders. Lift the query up.

---

## Option B — SWR

### Install

```bash
npx expo install swr @react-native-community/netinfo
```

### Quick Pattern

```ts
// src/services/fetcher.ts
import { apiClient } from './apiClient';
import { z } from 'zod';

export const fetcher = <T>(schema: z.ZodSchema<T>) => async (url: string): Promise<T> => {
  const res = await apiClient.get(url);
  return schema.parse(res.data);
};
```

```ts
// src/features/products/api.ts
import useSWR from 'swr';
import { z } from 'zod';
import { fetcher } from '@/services/fetcher';

const Product = z.object({ id: z.string(), title: z.string() });
const ProductsResponse = z.array(Product);

export function useProductsQuery() {
  return useSWR('/products', fetcher(ProductsResponse));
}
```

Mutate (refresh after action):

```ts
import { mutate } from 'swr';
mutate('/products'); // re-fetches that key
```

App-state integration:

```ts
// src/lib/swr-config.tsx
import { SWRConfig } from 'swr';
import { AppState } from 'react-native';
import NetInfo from '@react-native-community/netinfo';

<SWRConfig
  value={{
    provider: () => new Map(),
    isVisible: () => true,
    isOnline: () => true,
    initFocus(callback) {
      let state = AppState.currentState;
      const sub = AppState.addEventListener('change', (next) => {
        if (state.match(/inactive|background/) && next === 'active') callback();
        state = next;
      });
      return () => sub.remove();
    },
    initReconnect(callback) {
      const unsub = NetInfo.addEventListener((s) => { if (s.isConnected) callback(); });
      return unsub;
    },
  }}
>
  <Stack />
</SWRConfig>;
```

### When to pick SWR

- Tiny API, want the smallest possible surface
- Simpler mental model than TanStack Query
- Coming from a Next.js/Vercel project that already uses it

### When NOT to pick SWR

- Need infinite queries + complex mutation orchestration (TanStack Query has richer APIs)
- Need offline persistence with built-in solutions (TanStack Query has more)

### Deep Dive

**Conditional fetching**:

```ts
const { data } = useSWR(userId ? `/users/${userId}` : null, fetcher(UserSchema));
```

`null` key skips the fetch. Cleaner than the `enabled` flag in TanStack Query.

**Pagination** uses `useSWRInfinite`:

```ts
import useSWRInfinite from 'swr/infinite';

const getKey = (page: number, prev: any) => {
  if (prev && !prev.nextPage) return null;
  return `/products?page=${page}`;
};

const { data, size, setSize } = useSWRInfinite(getKey, fetcher(ProductsPage));
```

### Common Pitfalls (SWR)

- **Skipping `initFocus`/`initReconnect`** — focus and online detection don't work on RN without it.
- **Global `mutate()` calls** — broadcast to every consumer; intended but easy to over-invalidate.
- **Key strings instead of arrays** — works, but you lose the ability to invalidate by prefix.

---

## Option C — Apollo Client

### Install

```bash
npx expo install @apollo/client graphql
```

### Quick Pattern

`src/lib/apollo.ts`:

```ts
import { ApolloClient, InMemoryCache, HttpLink } from '@apollo/client';

export const apolloClient = new ApolloClient({
  link: new HttpLink({ uri: 'https://api.example.com/graphql' }),
  cache: new InMemoryCache(),
});
```

Provider:

```tsx
import { ApolloProvider } from '@apollo/client';
import { apolloClient } from '@/lib/apollo';

<ApolloProvider client={apolloClient}>
  <Stack />
</ApolloProvider>
```

Queries:

```ts
import { gql, useQuery } from '@apollo/client';

const PRODUCTS = gql`
  query Products { products { id title priceCents } }
`;

export function useProductsQuery() {
  return useQuery(PRODUCTS);
}
```

### When to pick Apollo

- GraphQL backend
- Need normalized cache (mutations automatically update other queries)
- Team has GraphQL Codegen for typed queries

### When NOT to pick Apollo

- REST backend (don't add GraphQL just to use Apollo)
- Small project where Apollo's bundle size hurts

### Deep Dive

**Type generation** is the killer feature when paired with `@graphql-codegen`:

```bash
npm i -D @graphql-codegen/cli @graphql-codegen/client-preset
```

`codegen.ts` generates typed hooks from `.graphql` schemas — `useProductsQuery()` becomes fully typed.

**Cache normalization** means a mutation that updates a `Product` automatically refreshes every query that referenced that product. This is the trade for accepting GraphQL's complexity.

### Common Pitfalls (Apollo)

- **No `cache.modify` after mutations** — list queries don't refresh.
- **Using Apollo for REST** — there are GraphQL-over-REST adapters but the value evaporates. Use TanStack Query.
- **Bundle bloat** — `@apollo/client` is large. Worth it for GraphQL, painful otherwise.

---

## Option D — RTK Query

### Install

Already included with Redux Toolkit:

```bash
npx expo install @reduxjs/toolkit react-redux
```

### Quick Pattern

```ts
// src/services/api.ts
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

export const api = createApi({
  reducerPath: 'api',
  baseQuery: fetchBaseQuery({ baseUrl: 'https://api.example.com' }),
  tagTypes: ['Product'],
  endpoints: (builder) => ({
    getProducts: builder.query<Product[], void>({
      query: () => '/products',
      providesTags: ['Product'],
    }),
    createProduct: builder.mutation<Product, CreateProductInput>({
      query: (body) => ({ url: '/products', method: 'POST', body }),
      invalidatesTags: ['Product'],
    }),
  }),
});

export const { useGetProductsQuery, useCreateProductMutation } = api;
```

Register in store:

```ts
import { configureStore } from '@reduxjs/toolkit';
import { api } from '@/services/api';

export const store = configureStore({
  reducer: { [api.reducerPath]: api.reducer, /* ...slices */ },
  middleware: (gdm) => gdm().concat(api.middleware),
});
```

### When to pick RTK Query

- Already picked Redux Toolkit
- Want one cache system, not two (TanStack Query + RTK)
- Team familiar with Redux patterns

### When NOT to pick RTK Query

- Not using Redux Toolkit (don't add Redux just for the query layer)

### Deep Dive

**Tags** drive cache invalidation. A mutation with `invalidatesTags: ['Product']` re-fetches every query with `providesTags: ['Product']`. Hierarchical tags (`{ type: 'Product', id }`) give per-entity granularity.

### Common Pitfalls (RTK Query)

- **Running TanStack Query alongside RTK Query** — duplicate cache, contradictory state.
- **Forgetting `api.middleware`** — automatic refetch on focus/reconnect breaks.

---

## Cross-Option Notes

- All four support runtime response validation — always pair with Zod (or Yup, or io-ts) regardless of pick.
- All four work fine with React Hook Form for write paths (mutate from `onSubmit`).
- Picking two server-data libraries for the same project is almost always wrong — pick one.
