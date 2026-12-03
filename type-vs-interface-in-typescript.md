# Type vs Interface in TypeScript: Core Differences and When to Use Which

## Introduction

In TypeScript, both `type` aliases and `interface` help us define the structure of data. Many developers get confused because they look very similar at first. However, they have some important differences under the hood.

## Detailed Explanation

First, an `interface` is mainly used to describe the shape of an object, while a `type` alias can define objects, primitives, union types, and tuples. For example, `type ID = string | number` is only possible with `type`.

Second, `interface` supports declaration merging. If you define the same `interface` twice, TypeScript merges them together automatically. Doing this with a `type` causes a duplicate identifier error.

Third, we extend an `interface` using the `extends` keyword, whereas a `type` uses the intersection (`&`) symbol.

Here is a practical example from an online shop:

```ts
// Using type for union values
type PaymentMethod = "bkash" | "nagad" | "card";

// Using interface for object structure
interface Order {
  id: number;
  amount: number;
}

interface Order {
  method: PaymentMethod; // Automatically merged
}
```

So, when should you choose one over the other? Use `interface` when defining object structures, class contracts, or library APIs that others might extend later. In real projects, many teams default to `interface` for React props and API responses. Choose `type` when you need union types, tuples, or function signatures.

## Conclusion

Both `type` and `interface` are great tools for writing safe code. Pick `interface` for standard objects and `type` for unions or complex types, and keep your style consistent across the project.
