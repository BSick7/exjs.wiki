All methods are scoped to `exjs` namespace.  The extension method `en()` is attached to `Array.prototype` to allow for terse usage.

The IEnumerable pattern is an imitation of C#'s IEnumerable pattern:
```typescript
interface IEnumerable<T> {
  getEnumerator(): IEnumerator<T>;
}
interface IEnumerator<T> {
  current: T;
  moveNext(): boolean;
}
```

This interfaces allows enumerable methods to be deferred until execution is necessary.
```typescript
interface ISomething {
  member1: any;
}
var arr: ISomething[] = [];
// ...Fill array
var e = arr.en()
  .select(x => x.member1);
// At this point, we have not enumerated
var m1s = e.toArray();
// Now we have enumerated and projected 'member1' to a separate array.
```

#### [IEnumerator&lt;T&gt;](IEnumerator&lt;T&gt;)
* current: T - current enumerator item
* moveNext(): boolean - advances enumerator position, returns false if no elements are left


#### IEnumerable&lt;T&gt;
* getEnumerator(): [IEnumerator&lt;T&gt;](API-Reference#ienumeratort) - creates enumerator on `this` enumerable
* aggregate<TAccumulate>(seed: TAccumulate, accumulator: (acc: TAccumulate, cur: T) => TAccumulate): TAccumulate;
* all(predicate?: (t: T, index?: number) => boolean): boolean;
* any(predicate?: (t: T, index?: number) => boolean): boolean;
* apply<T>(action: (t: T, index?: number) => void): IEnumerable<T>;
* at(index: number): T;
* average(selector?: (t: T) => number): number;
* concat(second: IEnumerable<T>): IEnumerable<T>;
* concat(second: T[]): IEnumerable<T>;
* count(predicate?: (t: T) => boolean): number;
* distinct(comparer?: (f: T, s: T) => boolean): IEnumerable<T>;
* except(second: IEnumerable<T>, comparer?: (f: T, s: T) => boolean): IEnumerable<T>;
* except(second: T[], comparer?: (f: T, s: T) => boolean): IEnumerable<T>;
        first(match?: (t: T) => boolean): T;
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