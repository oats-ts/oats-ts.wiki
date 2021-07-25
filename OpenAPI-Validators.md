# Validators generator

Validators are designed to check if your data has the correct shape according to your OpenAPI spec, and give you readable error messages (without throwing `Error`s), that you can use either on the UI or during development.

## Basic usage

The validators generator will generate validators for each named schema that take `any` argument and check if it matches given schema.

These validators will never throw an error, no matter what input you pass in. In case they do it's a bug, please report it.

### Configuration

- `name` - Commonly required among all generators, see [OpenAPI generators](OpenAPI-Generators)
- `path` - Commonly required among all generators, see [OpenAPI generators](OpenAPI-Generators)
- `references` - In case it's `true`, references will be checked using their respective validators (if any) or with deep checks, otherwise references will not be checked. References for union types, and direct, named references will always be checked, no matter if `references` is `true` or `false`.
- `arrays` - In case it's `true`, array items will be checked, otherwise arrays will typed checked, and their items never validated.
- `records` - In case it's `true`, record values will be checked, otherwise records will be type checked, and their key-value pairs never checked.

### Example

```ts
import { validators } from `@oats-ts/openapi-validators-generator`;

const validatorsGenerator = validators({
  name: nameProvider,
  path: byTarget("src/generated"),
  references: true,
  arrays: true,
  records: true,
});
```

## Validation tooling

For validating the `@oats-ts/validators` package is being used. `Validator`s will be created by function composition. A `Validator` function looks like this:

```ts
export type Validator<T> = (
  input: T,
  config?: Partial<ValidatorConfig>
) => Issue[];
```

The returned `Issue`s has the following shape:

```ts
export type Issue = {
  severity: Severity;
  type: string;
  path: string;
  message: string;
};

export type Severity = "error" | "warning" | "info";
```

The package also exposes a few basic validators, that are used by this package (and is used all over the generators as well):

- `any` - Any value passes
- `boolean` - `boolean` values pass (checked by `typeof x === "boolan"`)
- `number` - `number` values pass (checked by `typeof x === "number"`)
- `string` - `string` values pass (checked by `typeof x === "string"`)
- `nil` - `null` and `undefined` values pass (checked by `x === null || x === undefined`)
- `object` - `object` values pass (checked by `typeof x === "object" && x !== null`)
- `array` - `array` values pass (checked by `Array.isArray(x)`)
- `optional(validator)` - To pass, value must be either `null` / `undefined`, or pass the argument `validator`.
- `literal(value)` - To pass, value must be equal (`===`) the given `value`
- `record(keyValidator, valueValidator)` - To pass, value must be an object, and each of it's keys must pass `keyValidator` and each of it's values must pass `valueValidator`
- `enumeration(values)` - To pass, value must be equal (`===`) one of the given `values`
- `combine(validators)` - To pass, value must pass each of `validators`
- `shape(validators, allowExtraKeys)` - To pass, value must be an object, and have the same structure as `validators`. Optionally if `allowExtraKeys` is set to `true`, extra keys are permitted.
- `items(validator)` - To pass, value must be an array, and each of it's values must pass `validator`
- `union(validators)` - To pass, value must pass one of `validators`
  `lazy(() => validator)` - To pass, value must pass the `validator` returned by argument function. Used to avoid issues with declaration order.

## Output

### Example #1

Named object with primitive fields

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
import {
  boolean,
  number,
  object,
  optional,
  shape,
  string,
} from "@oats-ts/validators";

export const namedObjectValidator = object(
  shape({
    booleanProperty: boolean(),
    numberProperty: number(),
    optionalBooleanProperty: optional(boolean()),
    optionalNumberProperty: optional(number()),
    optionalStringProperty: optional(string()),
    stringProperty: string(),
  })
);
```

### Example #2

Named object with with complex fields

**OpenAPI**

```jsonc
{
  // ...
  "components": {
    "schemas": {
      "NamedComplexObject": {
        "properties": {
          "stringArrayProperty": {
            "type": "array",
            "items": {
              "type": "string"
            }
          },
          "recordProperty": {
            "type": "object",
            "additionalProperties": {
              "type": "boolean"
            }
          },
          "enumProperty": {
            "type": "string",
            "enum": ["Racoon", "Dog", "Cat"]
          },
          "enumReferenceProperty": {
            "$ref": "#/components/schemas/NamedEnum"
          },
          "referenceProperty": {
            "$ref": "#/components/schemas/NamedRecord"
          },
          "referenceArrayProperty": {
            "type": "array",
            "items": {
              "$ref": "#/components/schemas/NamedRecord"
            }
          },
          "referenceRecordProperty": {
            "additionalProperties": {
              "$ref": "#/components/schemas/NamedRecord"
            }
          }
        }
      }
    }
  }
}
```

**Output**

```ts
import {
  array,
  boolean,
  enumeration,
  items,
  lazy,
  object,
  optional,
  record,
  shape,
  string,
} from "@oats-ts/validators";

export const namedComplexObjectValidator = object(
  shape({
    enumProperty: optional(enumeration(["Racoon", "Dog", "Cat"])),
    enumReferenceProperty: optional(lazy(() => namedEnumValidator)),
    recordProperty: optional(object(record(string(), boolean()))),
    referenceArrayProperty: optional(
      array(items(lazy(() => namedRecordValidator)))
    ),
    referenceProperty: optional(lazy(() => namedRecordValidator)),
    referenceRecordProperty: optional(
      object(
        record(
          string(),
          lazy(() => namedRecordValidator)
        )
      )
    ),
    stringArrayProperty: optional(array(items(string()))),
  })
);
```
