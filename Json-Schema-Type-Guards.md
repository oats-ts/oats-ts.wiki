Type guards are typescripts way to typecheck and typecast a value of unknow type at the same time. Read more about it [here](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#using-type-predicates).

## Basic usage

The type guards generator will generate type guard functions for all the named schemas in the given OpenAPI spec.

These functions will never throw an error, no matter what input you pass in. In case they do it's a bug, please report it.

Type guards have 2 flavours. These are distinguished by the configuration you provide.

### Info

- ID: `json-schema/type-guards`
- Package: `@oats-ts/json-schema-type-guards-generator`

### Configuration

Type guards will be generated for each named type. Type guards help safely determining if a value of `unknown` or `any` type is matching a type in you are looking for.

### Configuration

- `ignore` - Function that will run with each schema (not just the top level, named schemas), and if it returns `true`, no type guard will be generated for the given schema part. This is helpful in case you have big array/record fields or entities, that would be costly to check.

### Example

```ts
import { typeGuards } from `@oats-ts/openapi-type-guards-generator`;

const typeGuardsGenerator = typeGuards({
  // Generated type guard will skip each schema that has an x-ignore-validation field which is true.
  ignore: (schema: any, uri: string) => Boolean(schema["x-ignore-validation"])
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
    typeof input === 'object' &&
    // Required fields must be of appropriate type
    typeof input.booleanProperty === 'boolean' &&
    typeof input.numberProperty === 'number' &&
    // Optional fields can be either null/undefined or the appropriate type
    (input.optionalBooleanProperty === null ||
      input.optionalBooleanProperty === undefined ||
      typeof input.optionalBooleanProperty === 'boolean') &&
    (input.optionalNumberProperty === null ||
      input.optionalNumberProperty === undefined ||
      typeof input.optionalNumberProperty === 'number') &&
    (input.optionalStringProperty === null ||
      input.optionalStringProperty === undefined ||
      typeof input.optionalStringProperty === 'string') &&
    typeof input.stringProperty === 'string'
  );
}
```

# Arrays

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

```ts
export function isNamedStringArray(input: any): input is NamedStringArray {
  return Array.isArray(input) && input.every((item: any) => typeof item === 'string');
}
```

# Records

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

```ts
export function isNamedRecord(input: any): input is NamedRecord {
  return (
    input !== null && typeof input === 'object' && Object.keys(input).every((key) => typeof input[key] === 'number')
  );
}
```

# References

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

```ts
export function isNamedComplexObject(input: any): input is NamedComplexObject {
  return (
    input !== null &&
    typeof input === 'object' &&
    (input.referenceProperty === null ||
      input.referenceProperty === undefined ||
      isNamedRecord(input.referenceProperty))
  );
}
```

# Ignoring partial schemas

In case you have expensive to check fields, that don't need to be fully validated, you can easily ignore them, by using the generators `ignore` parameter.

**OpenAPI**

```jsonc
{
  // ...
  "components": {
    "schemas": {
      "SchemaWithBigFields": {
        "type": "object",
        "required": ["cheapToCheckField", "expensiveField", "expensiveRecord", "expensiveArray"],
        "properties": {
          "cheapToCheckField": {
            "type": "string"
          },
          "expensiveField": {
            "type": "number",
            "x-ignore-validation": true
          },
          "expensiveRecord": {
            "type": "object",
            "additionalProperties": {
              "type": "number",
              "x-ignore-validation": true
            }
          },
          "expensiveArray": {
            "type": "array",
            "items": {
              "type": "string",
              "x-ignore-validation": true
            }
          }
        }
      }
    }
  }
}
```

**Generator**

```ts
typeGuards({
  ignore: (schema: any) => Boolean(schema['x-ignore-validation']),
});
```

**Output**

```ts
export function isSchemaWithBigFields(input: any): input is SchemaWithBigFields {
  return (
    input !== null &&
    typeof input === 'object' &&
    typeof input.cheapToCheckField === 'string' &&
    Array.isArray(input.expensiveArray) &&
    input.expensiveRecord !== null &&
    typeof input.expensiveRecord === 'object'
  );
}
```

While omitting the `x-ignore-validation` field or the `ignore` configuration parameter results in fully checking everything:

```ts
export function isSchemaWithBigFields(input: any): input is SchemaWithBigFields {
  return (
    input !== null &&
    typeof input === 'object' &&
    typeof input.cheapToCheckField === 'string' &&
    Array.isArray(input.expensiveArray) &&
    input.expensiveArray.every((item: any) => typeof item === 'string') &&
    typeof input.expensiveField === 'number' &&
    input.expensiveRecord !== null &&
    typeof input.expensiveRecord === 'object' &&
    Object.keys(input.expensiveRecord).every((key) => typeof input.expensiveRecord[key] === 'number')
  );
}
```
