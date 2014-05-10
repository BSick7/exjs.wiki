#### getEnumerator
```typescript
getEnumerator(): IEnumerator<T>;
```
Creates an enumerator on `this` enumerable.

#### aggregate
```typescript
aggregate<TAccumulate>(seed: TAccumulate, accumulator: (acc: TAccumulate, cur: T) => TAccumulate): TAccumulate;
```
Aggregates items beginning with a `seed` value and an `accumulator` function.

#### all
```typescript
all(predicate?: (t: T, index?: number) => boolean): boolean;
```
Verifies that projections of all items using the `predicate` function evaluate to true.

#### any
```typescript
any(predicate?: (t: T, index?: number) => boolean): boolean;
```
Verifies that a projection of any item using the `predicate` function evaluates to true.

#### apply
```typescript
apply<T>(action: (t: T, index?: number) => void): IEnumerable<T>;
```
**Does not enumerate.** Applies `action` function to all items in the list upon execution.

#### at
```typescript
at(index: number): T;
```
Retrieves the item at `index`.

#### average
```typescript
average(selector?: (t: T) => number): number;
```
Aggregates all items by taking the average.  Can optionally project items using `selector` function to use for averaging.

#### concat
```typescript
concat(second: IEnumerable<T>): IEnumerable<T>;
concat(second: T[]): IEnumerable<T>;
```
**Does not enumerate.** Concatenates an IEnumerable or Array into one single IEnumerable.

#### count
```typescript
count(predicate?: (t: T) => boolean): number;
```
Counts the number of items.  Can optionally filter items using the `predicate` function.

* distinct(comparer?: (f: T, s: T) => boolean): IEnumerable<T>;
* except(second: IEnumerable<T>, comparer?: (f: T, s: T) => boolean): IEnumerable<T>;
* except(second: T[], comparer?: (f: T, s: T) => boolean): IEnumerable<T>;
* first(match?: (t: T) => boolean): T;
        groupBy<TKey>(keySelector: (t: T) => TKey, comparer?: (k1: TKey, k2: TKey) => boolean): IEnumerable<IGrouping<TKey, T>>;
        intersect(second: IEnumerable<T>, comparer?: (f: T, s: T) => boolean): IEnumerable<T>;
        intersect(second: T[], comparer?: (f: T, s: T) => boolean): IEnumerable<T>;
        join<TInner, TKey, TResult>(inner: IEnumerable<TInner>, outerKeySelector: (t: T) => TKey, innerKeySelector: (t: TInner) => TKey, resultSelector: (o: T, i: TInner) => TResult, comparer?: (k1: TKey, k2: TKey) => boolean): IEnumerable<TResult>;
        join<TInner, TKey, TResult>(inner: TInner[], outerKeySelector: (t: T) => TKey, innerKeySelector: (t: TInner) => TKey, resultSelector: (o: T, i: TInner) => TResult, comparer?: (k1: TKey, k2: TKey) => boolean): IEnumerable<TResult>;
        last(match?: (t: T) => boolean): T;
        max(selector?: (t: T) => number): number;
        min(selector?: (t: T) => number): number;
        orderBy<TKey>(keySelector: (t: T) => TKey, comparer?: (f: TKey, s: TKey) => number): IOrderedEnumerable<T>;
        orderByDescending<TKey>(keySelector: (t: T) => TKey, comparer?: (f: TKey, s: TKey) => number): IOrderedEnumerable<T>;
        reverse(): IEnumerable<T>;
        select<TResult>(selector: (t: T, index?: number) => TResult): IEnumerable<TResult>;
        selectMany<TResult>(selector: (t: T) => IEnumerable<TResult>): IEnumerable<TResult>;
        selectMany<TResult>(selector: (t: T) => TResult[]): IEnumerable<TResult>;
        skip(count: number): IEnumerable<T>;
        skipWhile(predicate: (t: T, index?: number) => boolean): IEnumerable<T>;
        sum(selector?: (t: T) => number): number;
        take(count: number): IEnumerable<T>;
        takeWhile(predicate: (t: T, index?: number) => boolean): IEnumerable<T>;
        toArray(): T[];
        union(second: IEnumerable<T>, comparer?: (f: T, s: T) => boolean): IEnumerable<T>;
        union(second: T[], comparer?: (f: T, s: T) => boolean): IEnumerable<T>;
        where(filter: (t: T) => boolean): IEnumerable<T>;
        zip<TSecond, TResult>(second: IEnumerable<TSecond>, resultSelector: (f: T, s: TSecond) => TResult): IEnumerable<TResult>;
        zip<TSecond, TResult>(second: TSecond[], resultSelector: (f: T, s: TSecond) => TResult): IEnumerable<TResult>;