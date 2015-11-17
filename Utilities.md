This page lists all the utility functions for exjs.

### anonymous
```typescript
declare module exjs {
    function anonymous<T>(iterator: (en: IEnumerator<T>) => boolean): IEnumerableEx<T>;
}
```
Creates an [IEnumerable](IEnumerable) with an anonymous [IEnumerator](IEnumerator).  This helps the developer quickly create an enumerable while focusing on the enumeration procedure.

### range
```typescript
declare module exjs {
    function range(start: number, end: number, increment?: number): IEnumerable<number>;
}
```
Creates an [IEnumerable](IEnumerable) of numbers based on `start`, `end`, and an optional `increment`.  Resulting items are contained with the range [`start`, `end`).