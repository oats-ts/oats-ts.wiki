# OpenAPI generators

OpenAPI generators provided by this project, share a set of common traits.

- Each generate one or more `OpenAPIGeneratorTarget`s
- The configuration of each generator extends `OpenAPIGeneratorConfig` which requires the following 2 fields:
  - Each require a `name` function as parameter. This will help defining the name of the generated ast.
  - Each require a `path` function as parameter. This will help defining where the generated content should be written on your disc.

## The `name` function

It's a function of the following signature:

```ts
name(input: any, originalName: string, target: string): string
```

- `input` - An OpenAPI schema, operation, parameter, etc.
- `originalName` - The name provided for input in the OpenAPI document. In many cases the intended name isn't part of `input`, eg.: `"schemas"` field defines names separately, so this field comes separate to avoid extra lookups.
- `target` - In case you are using OpenAPI, this will be one of `OpenAPIGeneratorTarget`'s values, in case you define extra generators, use your own.
- Expected to return a valid `string` name for the given input, or `undefined` in case it doesn't have one.

There is a `nameProvider` function exposed in the `@oats-ts/openapi` package, that gives you reasonable default names.

## The `path` function

```ts
path(input: any, name: NameProvider, target: string): string;
```

- `input` - An OpenAPI schema, operation, parameter, etc.
- `name` - A function that takes `input` and a `target`, and returns a name computed by your provided `name` function.
- `target` - In case you are using OpenAPI, this will be one of `OpenAPIGeneratorTarget`'s values, in case you define extra generators, use your own.
- Expected to return a valid `string` OS dependent path for the given input.

There are multiple path providers exposed in the package, that give you the following by default.

- `singleFile` - This will provide the same path for each item, meaning all goes into the same file.
- `byTarget` - This will povide the name based on the generator target. You can customize this.
- `byName` - This will provide a separate path for each generated item. The name of the file for each will be `<nameFromNameFn>.ts`
- `byNameAndTarget` - In addition to `byName` this will place each generated item into a folder based on the generator target. `<folderByTarget>/<nameFromNameFn>.ts`
