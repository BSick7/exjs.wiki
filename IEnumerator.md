## IEnumerator&lt;T&gt;
An interface defined for generic enumeration through a set of data.

### current
```typescript
current: T;
```
Current item in enumerator.

### moveNext
```typescript
moveNext(): boolean;
```
Advances enumerator position, returns false if no elements are left