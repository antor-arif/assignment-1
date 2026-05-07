# How do `Generics` allow you to build reusable components and functions that stay strictly typed regardless of the data structures passed in?

With generics you can design reusable functions and components that are strictly tightly typed for varied inputs. Generics parameterise types so there is one implementation for numerous data shapes, rather than copying code for each data shape.

Consider a utility that returns the first element of an array. Without generics you'd lose type information:

```ts
function firstElement(arr: any[]): any {
  return arr[0];
}
```
With generics you keep the element type:

```ts
function firstElement<T>(arr: T[]): T | undefined {
  return arr[0];
}

const n = firstElement<number>([1, 2, 3]); 
const s = firstElement(['a', 'b']);
```

