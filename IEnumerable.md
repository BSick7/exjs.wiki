## IEnumerable&lt;T&gt;
Provides an interface for enumerating data sets, transforming, and manipulating data.

### getEnumerator
```typescript
getEnumerator(): IEnumerator<T>;
```
Creates an enumerator on `this` enumerable.

### aggregate
```typescript
aggregate<TAccumulate>(seed: TAccumulate, accumulator: (acc: TAccumulate, cur: T) => TAccumulate): TAccumulate;
```
Aggregates items beginning with a `seed` value and an `accumulator` function.

### all
```typescript
all(predicate?: (t: T, index?: number) => boolean): boolean;
```
Verifies that projections of all items using the `predicate` function evaluate to true.

### any
```typescript
any(predicate?: (t: T, index?: number) => boolean): boolean;
```
Verifies that a projection of any item using the `predicate` function evaluates to true.

### apply
```typescript
apply<T>(action: (t: T, index?: number) => void): IEnumerable<T>;
```
**Does not enumerate.** Applies `action` function to all items in the list upon execution.

### at
```typescript
at(index: number): T;
```
Retrieves the item at `index`.

### average
```typescript
average(selector?: (t: T) => number): number;
```
Aggregates all items by taking the average.  Can optionally project items using `selector` function to use for averaging.

### concat
```typescript
concat(second: IEnumerable<T>): IEnumerable<T>;
concat(second: T[]): IEnumerable<T>;
```
**Does not enumerate.** Concatenates `this` IEnumerable and another IEnumerable or Array into one single IEnumerable.

### count
```typescript
count(predicate?: (t: T) => boolean): number;
```
Counts the number of items.  Can optionally filter items using the `predicate` function.

### distinct
```typescript
distinct(comparer?: (f: T, s: T) => boolean): IEnumerable<T>;
```
Enumerates items to discover distinct items.  If `comparer` is not specified, uses strict equality `===` to check for distinctness.  Otherwise, `comparer` is used to verify whether `f` and `s` are the same.

### except
```typescript
except(second: IEnumerable<T>, comparer?: (f: T, s: T) => boolean): IEnumerable<T>;
except(second: T[], comparer?: (f: T, s: T) => boolean): IEnumerable<T>;
```
Calculates the complement (`this` \ `second`).  If `comparer` is not specified, uses strict equality `===` to compare.  Otherwise, `comparer` is used to verify whether `f` and `s` are the same.

### first
```typescript
first(match?: (t: T) => boolean): T;
```
Finds the first item that passes the `match` function.  If no `match` function is specified, returns the first item.  If `this` enumerable is empty, returns `undefined`.

### groupBy
```typescript
groupBy<TKey>(keySelector: (t: T) => TKey, comparer?: (k1: TKey, k2: TKey) => boolean): IEnumerable<IGrouping<TKey, T>>;
```
Groups items into `IEnumerable<IGrouping<TKey, T>>` using the `keySelector` function to project a key element.  If `comparer` is not specified, uses strict equality `===` to compare the keys from `keySelector` function.  Otherwise, `comparer` is used to verify `k1` and `k2` are the same.  The first key seen in a group will be used as the `key` in the group.  See [IGrouping](IGrouping).

### intersect
```typescript
intersect(second: IEnumerable<T>, comparer?: (f: T, s: T) => boolean): IEnumerable<T>;
intersect(second: T[], comparer?: (f: T, s: T) => boolean): IEnumerable<T>;
```
Calculates the intersection (`this` ∩ `second`).  If `comparer` is not specified, uses strict equality `===` to compare.  Otherwise, `comparer` is used to verify whether `f` and `s` are the same.

### join
```typescript
join<TInner, TKey, TResult>(inner: IEnumerable<TInner>, outerKeySelector: (t: T) => TKey, innerKeySelector: (t: TInner) => TKey, resultSelector: (o: T, i: TInner) => TResult, comparer?: (k1: TKey, k2: TKey) => boolean): IEnumerable<TResult>;
join<TInner, TKey, TResult>(inner: TInner[], outerKeySelector: (t: T) => TKey, innerKeySelector: (t: TInner) => TKey, resultSelector: (o: T, i: TInner) => TResult, comparer?: (k1: TKey, k2: TKey) => boolean): IEnumerable<TResult>;
```

### last
```typescript
last(match?: (t: T) => boolean): T;
```

### max
```typescript
max(selector?: (t: T) => number): number;
```

### min
```typescript
min(selector?: (t: T) => number): number;
```

### orderBy
```typescript
orderBy<TKey>(keySelector: (t: T) => TKey, comparer?: (f: TKey, s: TKey) => number): IOrderedEnumerable<T>;
```

### orderByDescending
```typescript
orderByDescending<TKey>(keySelector: (t: T) => TKey, comparer?: (f: TKey, s: TKey) => number): IOrderedEnumerable<T>;
```

### reverse
```typescript
reverse(): IEnumerable<T>;
```

### select
```typescript
select<TResult>(selector: (t: T, index?: number) => TResult): IEnumerable<TResult>;
```

### selectMany
```typescript
selectMany<TResult>(selector: (t: T) => IEnumerable<TResult>): IEnumerable<TResult>;
selectMany<TResult>(selector: (t: T) => TResult[]): IEnumerable<TResult>;
```

### skip
```typescript
skip(count: number): IEnumerable<T>;
```

### skipWhile
```typescript
skipWhile(predicate: (t: T, index?: number) => boolean): IEnumerable<T>;
```

### sum
```typescript
sum(selector?: (t: T) => number): number;
```

### take
```typescript
take(count: number): IEnumerable<T>;
```

### takeWhile
```typescript
takeWhile(predicate: (t: T, index?: number) => boolean): IEnumerable<T>;
```

### toArray
```typescript
toArray(): T[];
```

### union
```typescript
union(second: IEnumerable<T>, comparer?: (f: T, s: T) => boolean): IEnumerable<T>;
union(second: T[], comparer?: (f: T, s: T) => boolean): IEnumerable<T>;
```
Calculates the union (`this` ∪ `second`).  If `comparer` is not specified, uses strict equality `===` to compare.  Otherwise, `comparer` is used to verify whether `f` and `s` are the same.

### where
```typescript
where(filter: (t: T) => boolean): IEnumerable<T>;
```


### zip
```typescript
zip<TSecond, TResult>(second: IEnumerable<TSecond>, resultSelector: (f: T, s: TSecond) => TResult): IEnumerable<TResult>;
zip<TSecond, TResult>(second: TSecond[], resultSelector: (f: T, s: TSecond) => TResult): IEnumerable<TResult>;
```