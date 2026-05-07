# Why is `any` labeled a "type safety hole," and why is `unknown` the safer choice for handling unpredictable data? Explain the concept of type narrowing.



Using `any` in TypeScript turns off the compiler's type checks, essentially opting out of the type system. This can lead to runtime errors, which TypeScript tries to prevent. The safer option is `unknown`. It will accept any value, but you have to narrow the type before you can use it. 

When you declare a variable as `any`, you are able to invoke any property or method on it with no compile-time errors:

```ts
let data: any; 
data = fetchFromExternalSource(); 
const result = data.notARealMethod(); 
```


unknown requires you to perform an explicit check (type narrowing) before using the value:

```ts
let payload: unknown = fetchFromExternalSource(); 
if (typeof payload === 'string') { 
    const upper = payload.toUpperCase();
}

if (Array.isArray(payload)) {
  const len = payload.length;
}
```
