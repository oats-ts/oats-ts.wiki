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

# Primitives

In order to keep this brief, the example shows primitive fields on an object. The type guard takes it into consideration if a field is required or not.

**OpenAPI**

```jsonc
{
  // ...
  "components": {
    "schemas": {
      "NamedObject": {
        "type": "object",
        "required": ["stringProperty", "numberProperty", "booleanProperty"],
        "properties": {
          "stringProperty": {
            "type": "string"
          },
          "optionalStringProperty": {
            "type": "string"
          },
          "numberProperty": {
            "type": "number"
          },
          "optionalNumberProperty": {
            "type": "number"
          },
          "booleanProperty": {
            "type": "boolean"
          },
          "optionalBooleanProperty": {
            "type": "boolean"
          }
        }
      }
    }
  }
}
```

**Output**

```ts
export function isNamedObject(input: any): input is NamedObject {
  return (
    // Basic type assertion
    input !== null &&
    typeof input === "object" &&
    // Required fields must be of appropriate type
    typeof input.booleanProperty === "boolean" &&
    typeof input.numberProperty === "number" &&
    // Optional fields can be either null/undefined or the appropriate type
    (input.optionalBooleanProperty === null ||
      input.optionalBooleanProperty === undefined ||
      typeof input.optionalBooleanProperty === "boolean") &&
    (input.optionalNumberProperty === null ||
      input.optionalNumberProperty === undefined ||
      typeof input.optionalNumberProperty === "number") &&
    (input.optionalStringProperty === null ||
      input.optionalStringProperty === undefined ||
      typeof input.optionalStringProperty === "string") &&
    typeof input.stringProperty === "string"
  );
}
```

# Arrays

Arrays are always type checked using `Array.isArray` (in case in an object field position, the same rules apply when they are required or optional as for primitive fields), and in case the `arrays` configuration `flag` is true their contents are validated.

**OpenAPI**

```jsonc
{
  // ...
  "components": {
    "schemas": {
      "NamedStringArray": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
  }
}
```

**Output**

In case `arrays` is `true`:

```ts
export function isNamedStringArray(input: any): input is NamedStringArray {
  return (
    Array.isArray(input) && input.every((item: any) => typeof item === "string")
  );
}
```

In case `arrays` is `false`:

```ts
export function isNamedStringArray(input: any): input is NamedStringArray {
  return Array.isArray(input);
}
```

# Records

Records are always type checked using `typeof` (in case in an object field position, the same rules apply when they are required or optional as for primitive fields), and in case the `records` configuration flag is `true` their contents are validated.

**OpenAPI**

```jsonc
{
  // ...
  "components": {
    "schemas": {
      "NamedRecord": {
        "type": "object",
        "additionalProperties": {
          "type": "number"
        }
      }
    }
  }
}
```

**Output**

In case `records` is `true`:

```ts
export function isNamedRecord(input: any): input is NamedRecord {
  return (
    input !== null &&
    typeof input === "object" &&
    Object.keys(input).every((key) => typeof input[key] === "number")
  );
}
```

In case `records` is `false`:

```ts
export function isNamedRecord(input: any): input is NamedRecord {
  return input !== null && typeof input === "object";
}
```

# References

References are only checked if the `references` flag is set to `true`.

**OpenAPI**

```jsonc
{
  // ...
  "components": {
    "schemas": {
      "NamedComplexObject": {
        "properties": {
          "referenceProperty": {
            "$ref": "#/components/schemas/NamedRecord"
          }
        }
      }
    }
  }
}
```

**Output**

In case `references` is `true`:

```ts
export function isNamedComplexObject(input: any): input is NamedComplexObject {
  return (
    input !== null &&
    typeof input === "object" &&
    (input.referenceProperty === null ||
      input.referenceProperty === undefined ||
      isNamedRecord(input.referenceProperty))
  );
}
```

In case `references` is `false`:

```ts
export function isNamedComplexObject(input: any): input is NamedComplexObject {
  return input !== null && typeof input === "object";
}
```
