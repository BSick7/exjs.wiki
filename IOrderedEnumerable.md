## IOrderedEnumerable&lt;T&gt;

Provides an interface for ordering sets of data.

Extends IEnumerable<T>. See [IEnumerable](IEnumerable) members.

### thenBy
```typescript
thenBy<TInnerKey>(keySelector: (t: T) => TInnerKey, comparer?: (f: TInnerKey, s: TInnerKey) => number): IOrderedEnumerable<T>;
```

### thenByDescending
```typescript
thenByDescending<TInnerKey>(keySelector: (t: T) => TInnerKey, comparer?: (f: TInnerKey, s: TInnerKey) => number): IOrderedEnumerable<T>;
```