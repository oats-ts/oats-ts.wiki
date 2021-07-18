# Type guards generator

Type guards are typescripts way to typecheck and typecast a value of unknow type at the same time. Read more about it [here](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#using-type-predicates).

## Basic usage

The type guards generator will generate type guard functions for all the named schemas in the given OpenAPI spec.

These functions will never throw an error, no matter what input you pass in. In case they do it's a bug, please report it.

Type guards have 2 flavours. These are distinguished by the configuration you provide.

## Discriminator-based type guards

In case you only want type guard functions for the type alternatives of discriminated union types (see [types generator](OpenAPI-Types) if this sounds unfamiliar), this might be the ideal choice for you. This is the most performant of all the options.

### Configuration

- `name` - Common required among all generators, see [OpenAPI generators](OpenAPI-Generators)
- `path` - Common required among all generators, see [OpenAPI generators](OpenAPI-Generators)
- `discriminatorBased` - Must be `true`

### Example

```ts
import { typeGuards } from `@oats-ts/openapi-type-guards-generator`;

const typeGuardsGenerator = typeGuards({
  name: nameProvider,
  path: byTarget("src/generated"),
  discriminatorBased: true,
});
```

## Output

No type guards will be generated for any type other than type alterntives of union types.

**OpenAPI**

```jsonc
{
  // ...
  "components": {
    "schemas": {
      "NamedUnion": {
        "discriminator": {
          "propertyName": "type",
          "mapping": {
            "NamedUnionLeaf1": "#/components/schemas/NamedUnionLeaf1",
            "NamedUnionLeaf2": "#/components/schemas/NamedUnionLeaf2"
          }
        },
        "oneOf": [
          {
            "$ref": "#/components/schemas/NamedUnionLeaf1"
          },
          {
            "$ref": "#/components/schemas/NamedUnionLeaf2"
          }
        ]
      },
      "NamedUnionLeaf1": {
        "type": "object",
        "properties": {
          "namedUnionLeaf1Property": {
            "type": "string"
          }
        }
      },
      "NamedUnionLeaf2": {
        "type": "object",
        "properties": {
          "namedUnionLeaf2Property": {
            "type": "number"
          }
        }
      }
    }
  }
}
```

**Output**

This will result in 2 generated type guard function, that only checks for the value of the discriminator field (other than object type and presence checks):

```ts
export function isNamedUnionLeaf1(input: any): input is NamedUnionLeaf1 {
  return (
    input !== null &&
    typeof input === "object" &&
    input.type === "NamedUnionLeaf1"
  );
}

export function isNamedUnionLeaf2(input: any): input is NamedUnionLeaf2 {
  return (
    input !== null &&
    typeof input === "object" &&
    input.type === "NamedUnionLeaf2"
  );
}
```

## Generic type guards

In case you want type guards for all the types in your schema, you can do that too. This will be less performant, and result in more code than the discriminator based option, but provide more safety.

### Configuration

- `name` - Common required among all generators, see [OpenAPI generators](OpenAPI-Generators)
- `path` - Common required among all generators, see [OpenAPI generators](OpenAPI-Generators)
- `references` - In case it's `true`, references will be checked using their respective type guards (if any) or with deep checks, otherwise references will not be checked.
- `arrays` - In case it's `true`, array items will be checked, otherwise arrays will only be tested using `Array.isArray`.
- `records` - In case it's `true`, record values will be checked, otherwise records will be type checked.
- `unionReferences` - In case `true`, union types will still be checked if `references` are turned off, otherwise union type guards will be useless if `references` are turned off, as they exclusively allow references (see [types generator](OpenAPI-Types) if this sounds unfamiliar).

### Example

```ts
import { typeGuards } from `@oats-ts/openapi-type-guards-generator`;

const typeGuardsGenerator = typeGuards({
  name: nameProvider,
  path: byTarget("src/generated"),
  references: true,
  arrays: true,
  records: true,
  unionReferences: true,
});
```

## Output

TODO
