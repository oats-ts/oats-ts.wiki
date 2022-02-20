Validators are designed to check if your data has the correct shape according to your OpenAPI spec, and give you readable error messages (without throwing `Error`s), that you can use either on the UI or during development.

## Basic usage

The validators generator will generate validators for each named schema that take `any` argument and check if it matches given schema.

These validators will never throw an error, no matter what input you pass in. In case they do it's a bug, please report it.

### Info

- ID: `json-schema/type-guards`
- Package: `@oats-ts/json-schema-type-guards-generator`

### Configuration

- `ignore` - Function that will run with each schema (not just the top level, named schemas), and if it returns `true`, no validator will be generated for the given schema part. This is helpful in case you have big array/record fields or entities, that would be costly to check.

### Example

```ts
import { validators } from `@oats-ts/json-schema-type-guards-generator`;

const validatorsGenerator = validators({
    // Generated validator will be "any"/ommited for all partial schemas that has an x-ignore-validation field which is true.
  ignore: (schema: any, uri: string) => Boolean(schema["x-ignore-validation"])
});
```

## Validation tooling

For validating the `@oats-ts/validators` package is being used. `Validator`s will be created by function composition. A `Validator` function looks like this:

```ts
export type Validator<T> = (input: T, config?: Partial<ValidatorConfig>) => Issue[];
```

The returned `Issue`s has the following shape:

```ts
export type Issue = {
  severity: Severity;
  type: string;
  path: string;
  message: string;
};

export type Severity = 'error' | 'warning' | 'info';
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
import { boolean, number, object, optional, shape, string } from '@oats-ts/validators';

export const namedObjectValidator = object(
  shape({
    booleanProperty: boolean(),
    numberProperty: number(),
    optionalBooleanProperty: optional(boolean()),
    optionalNumberProperty: optional(number()),
    optionalStringProperty: optional(string()),
    stringProperty: string(),
  }),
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
import { array, boolean, enumeration, items, lazy, object, optional, record, shape, string } from '@oats-ts/validators';

export const namedComplexObjectValidator = object(
  shape({
    enumProperty: optional(enumeration(['Racoon', 'Dog', 'Cat'])),
    enumReferenceProperty: optional(lazy(() => namedEnumValidator)),
    recordProperty: optional(object(record(string(), boolean()))),
    referenceArrayProperty: optional(array(items(lazy(() => namedRecordValidator)))),
    referenceProperty: optional(lazy(() => namedRecordValidator)),
    referenceRecordProperty: optional(
      object(
        record(
          string(),
          lazy(() => namedRecordValidator),
        ),
      ),
    ),
    stringArrayProperty: optional(array(items(string()))),
  }),
);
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
validators({
  ignore: (schema: any) => Boolean(schema['x-ignore-validation']),
});
```

**Output**

```ts
export const schemaWithBigFieldsTypeValidator = object(
  shape({
    cheapToCheckField: string(),
    expensiveArray: array(),
    expensiveField: any,
    expensiveRecord: object(),
  }),
);
```

While omitting the `x-ignore-validation` field or the `ignore` configuration parameter results in fully checking everything:

```ts
export const schemaWithBigFieldsTypeValidator = object(
  shape({
    cheapToCheckField: string(),
    expensiveArray: array(items(string())),
    expensiveField: number(),
    expensiveRecord: object(record(string(), number())),
  }),
);
```
