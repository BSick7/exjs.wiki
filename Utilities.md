This page lists all the utility functions for exjs.

### range
```typescript
declare module exjs {
    function range(start: number, end: number, increment?: number): IEnumerable<number>;
}
```
Creates an [IEnumerable](IEnumerable) of numbers based on `start`, `end`, and an optional `increment`.  Resulting items are contained with the range [`start`, `end`).