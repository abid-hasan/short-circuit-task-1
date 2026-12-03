# How TypeScript Compilation Works Under the Hood and the Role of `tsconfig.json`

## Introduction

In a browser app, we usually compile TypeScript to JavaScript before running it. When we run the TypeScript compiler (`tsc`), it translates our `.ts` files into standard `.js` files. Understanding this process helps us debug build issues faster.

## Detailed Explanation

Under the hood, `tsc` completes three main steps during compilation. First, the **parser** reads your TypeScript code and converts it into an Abstract Syntax Tree (AST). Second, the **type checker** inspects this tree to verify that your variables, functions, and objects follow the defined types. Third, the **emitter** performs type erasure—it completely removes all type annotations and outputs clean JavaScript code.

For example, look at how this TypeScript function changes:

```ts
function greet(name: string): string {
  return "Hello, " + name;
}
```

After `tsc` compiles it, the types disappear completely:

```js
function greet(name) {
  return "Hello, " + name;
}
```

Here, `tsconfig.json` acts as the instruction manual for `tsc`. It sits in your project root and controls how the compiler behaves. For instance, you can set the output JavaScript version, output folder, and strict type rules inside it:

```json
{
  "compilerOptions": {
    "target": "ES6",
    "outDir": "./dist",
    "strict": true
  }
}
```

With these settings saved in `tsconfig.json`, we can run `tsc` from the project folder without typing the same options each time.

## Conclusion

In short, `tsc` validates your types and strips them away to produce runnable JavaScript, while `tsconfig.json` keeps your build rules organized in one place.
