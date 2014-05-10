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

#### IEnumerator&lt;T&gt;
* current: T - current enumerator item
* moveNext(): boolean - advances enumerator position, returns false if no elements are left


#### IEnumerable&lt;T&gt;
* getEnumerator(): [IEnumerator&lt;T&gt;](API-Reference#ienumeratort) - creates enumerator on `this` enumerable
