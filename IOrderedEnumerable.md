## IOrderedEnumerable&lt;T&gt;

Provides an interface for ordering sets of data.  `thenBy` and `thenByDescending` can be used to cascade ordering functions.

Extends IEnumerable<T>. See [IEnumerable](IEnumerable) members.

### thenBy
```typescript
thenBy<TInnerKey>(keySelector: (t: T) => TInnerKey, comparer?: (f: TInnerKey, s: TInnerKey) => number): IOrderedEnumerable<T>;
```
**Does not enumerate.**  Creates an IOrderedEnumerable by ordering based on the key from the keySelector function. The optional comparer function can be used for custom comparison.

### thenByDescending
```typescript
thenByDescending<TInnerKey>(keySelector: (t: T) => TInnerKey, comparer?: (f: TInnerKey, s: TInnerKey) => number): IOrderedEnumerable<T>;
```
**Does not enumerate.**  Creates an IOrderedEnumerable by ordering in descending order based on the key from the keySelector function. The optional comparer function can be used for custom comparison.