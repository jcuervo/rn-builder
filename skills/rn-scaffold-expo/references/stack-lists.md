# Stack: Lists

## Overview

Lists render variable-length data with virtualization (recycling off-screen cells to keep memory bounded). Choice of list library matters because the wrong one tanks scroll FPS on data sets above a few dozen rows.

## Menu

| Option | One-line trade-off | Subpath |
|---|---|---|
| **FlashList v2** (Recommended) | Recycling-based, autosize layout, best perf for variable heights | `@shopify/flash-list` |
| FlatList | Built into RN, no extra dep, fine for static or homogeneous data | (built-in) |
| LegendList | Signals-friendly, newer, fine-grained subscriptions | `@legendapp/list` |

## Decision Flow

```
Long list of variable-height rows (anything > ~30 items)?
   └─ FlashList v2

Short list (< 30 items) or homogeneous fixed-height rows?
   └─ FlatList (built-in, no dep)

Using Legend State for client state?
   └─ LegendList (subscribes per-row to observables)

Static list of < 10 items?
   └─ Plain View + .map() — no virtualization needed

Never use ScrollView for variable-length data.
```

---

## Option A — FlashList v2 (Recommended)

### Install

```bash
npx expo install @shopify/flash-list
```

### Quick Pattern

```tsx
import { FlashList } from '@shopify/flash-list';

export function ProductList({ products }: { products: Product[] }) {
  return (
    <FlashList
      data={products}
      renderItem={({ item }) => <ProductCard product={item} />}
      keyExtractor={(item) => item.id}
      // FlashList v2: no estimatedItemSize required
    />
  );
}
```

### When to pick FlashList

- Default for any non-trivial list
- Variable row heights
- Long lists (hundreds to thousands of items)

### When NOT to pick FlashList

- Static 10-item list (overkill)
- Carousel with paging (use FlatList with `pagingEnabled` or `react-native-reanimated-carousel`)

### Deep Dive

**`keyExtractor` is required.** Without a stable key, FlashList re-mounts cells on every render. Index keys break recycling:

```tsx
keyExtractor={(item) => item.id}                  // GOOD
keyExtractor={(_, i) => i.toString()}             // BAD: breaks recycling
```

**Stable `renderItem`** — define outside the component, or use `useCallback` only if profiling shows wasted work:

```tsx
const renderItem = ({ item }: { item: Product }) =>
  <ProductCard product={item} />;
```

**Multiple cell types**:

```tsx
<FlashList
  data={feed}
  renderItem={({ item }) =>
    item.kind === 'ad' ? <AdCard ad={item} /> : <PostCard post={item} />
  }
  getItemType={(item) => item.kind}
  keyExtractor={(item) => item.id}
/>
```

`getItemType` lets FlashList recycle same-type cells together — significantly faster than fallback measurement.

**Infinite scroll**:

```tsx
import { useInfiniteQuery } from '@tanstack/react-query';

const { data, fetchNextPage, hasNextPage, isFetchingNextPage, refetch, isRefetching }
  = useInfiniteQuery({ ... });

const items = useMemo(() => data?.pages.flatMap((p) => p.items) ?? [], [data]);

<FlashList
  data={items}
  renderItem={({ item }) => <ProductCard product={item} />}
  keyExtractor={(item) => item.id}
  onEndReached={() => hasNextPage && !isFetchingNextPage && fetchNextPage()}
  onEndReachedThreshold={0.5}
  refreshing={isRefetching}
  onRefresh={refetch}
/>
```

**Sticky headers**:

```tsx
<FlashList
  data={sections}
  renderItem={({ item }) => <Row item={item} />}
  stickyHeaderIndices={sectionHeaderIndices}
  keyExtractor={(item) => item.id}
/>
```

### Common Pitfalls (FlashList)

- **Index `keyExtractor`** — breaks recycling, causes flicker on reorder.
- **Passing `estimatedItemSize` in v2** — harmless but outdated; remove it.
- **Nested FlashList inside ScrollView** — virtualization breaks. Use `ListHeaderComponent` / `ListFooterComponent`.
- **Heavy `renderItem`** — wrap expensive work in `useMemo` *inside* the cell, not in the parent.

---

## Option B — FlatList (Built-in)

### Install

None.

### Quick Pattern

```tsx
import { FlatList } from 'react-native';

<FlatList
  data={products}
  renderItem={({ item }) => <ProductCard product={item} />}
  keyExtractor={(item) => item.id}
  initialNumToRender={10}
  maxToRenderPerBatch={10}
  windowSize={5}
  removeClippedSubviews
/>
```

### When to pick FlatList

- Tiny app, allergic to deps
- Short list (< 30 items)
- Static / fixed-height rows with simple layout
- Carousel with `pagingEnabled` + `horizontal`

### When NOT to pick FlatList

- Long list (hundreds+ items) — FlashList wins on memory and FPS
- Variable row heights — FlatList re-measures, FlashList recycles

### Deep Dive

**Performance knobs** for FlatList:

| Prop | Effect |
|---|---|
| `initialNumToRender` | How many cells render on first mount |
| `maxToRenderPerBatch` | How many per batch during scroll |
| `windowSize` | How many screens worth of cells stay mounted (default 21, very high) |
| `removeClippedSubviews` | Unmounts off-screen cells (Android) |
| `getItemLayout` | Skips measurement when row height is known and uniform |

`windowSize={5}` (5 screens) is a sane default for most apps; the RN default (21) is wasteful.

### Common Pitfalls (FlatList)

- **No `keyExtractor`** — same problem as FlashList; falls back to index, breaks recycling.
- **Default `windowSize: 21`** — keeps 21 screens of cells mounted. Lower it.
- **Inline `renderItem={() => ...}`** — new reference every render; defeats memo. Define outside or wrap in `useCallback`.

---

## Option C — LegendList

### Install

```bash
npx expo install @legendapp/list @legendapp/state
```

### Quick Pattern

```tsx
import { LegendList } from '@legendapp/list';
import { observable } from '@legendapp/state';

const products$ = observable<Product[]>([]);

<LegendList
  data={products$}
  renderItem={({ item$ }) => <ProductCard product$={item$} />}
  keyExtractor={(item) => item.id}
/>
```

Each row subscribes to its own `item$` observable, so updates to one row don't re-render others.

### When to pick LegendList

- Project uses Legend State for client state
- Need per-row fine-grained reactivity
- Rows update independently and frequently

### When NOT to pick LegendList

- Not using Legend State
- Project standardized on FlashList already
- Less mature than FlashList; smaller ecosystem

### Deep Dive

LegendList is purpose-built to pair with Legend State observables. Its recycling model is similar to FlashList, but its data model is observable-first.

### Common Pitfalls (LegendList)

- **Mixing with non-observable data** — defeats the per-row subscription benefit.
- **Younger ecosystem** — fewer Stack Overflow answers and patterns documented.

---

## Cross-Option Notes

- **Never `ScrollView` for variable-length data.** It renders every item up-front; memory and scroll FPS suffer.
- **`renderItem` stability matters for all options** — new function references every render = wasted work.
- **`keyExtractor` is non-negotiable** — index keys break recycling regardless of which list lib you pick.
- **Performance work** belongs in the Callstack skill (`~/.claude/skills/react-native-best-practices/references/js-lists-flatlist-flashlist.md`) — that's the perf reference, this is the menu.
