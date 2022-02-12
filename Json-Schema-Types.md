Accurate typings is the most essential for working with any API. Since OpenAPI uses a variant of JSON schema, which was meant for _validating_ types, some fields are ignored, and some have restrictions on them, in order to create reasonable Typescript typings. On this page you'll see examples for each.

## Basic usage

The types generator will generate a named Typescript type for each named schema in your OpenAPI document.

### Info

- ID: `json-schema/type-guards`
- Package: `@oats-ts/json-schema-type-guards-generator`

### Configuration:

- `documentation` - In case `true`, the `description` and `deprecated` fields will be used to generate JSDoc on types and fields (if present).

### Example:

```ts
import { types } from `@oats-ts/openapi-types-generator`;

const typesGenerator = types({ documentation: true });
```

## Output

This section will give you examples of the schemas this generator will recognize, and the outputs you can expect.

## string

**OpenAPI**

```jsonc
{
  // ...
  "components": {
    "schemas": {
      "NamedString": {
        "type": "string"
      }
    }
  }
}
```

**Output**

```ts
export type NamedString = string;
```

## number

**OpenAPI**

```jsonc
{
  // ...
  "components": {
    "schemas": {
      "NamedNumber": {
        "type": "number" // Or "integer"
      }
    }
  }
}
```

**Output**

```ts
export type NamedNumber = number;
```

## boolean

**OpenAPI**

```jsonc
{
  // ...
  "components": {
    "schemas": {
      "NamedBoolean": {
        "type": "boolean"
      }
    }
  }
}
```

**Output**

```ts
export type NamedBoolean = boolean;
```

## literal

> **WARNING**: This is a standard json schema feature that is not supported by the OpenAPI spec (yet). **Use it with caution**. Documentation can be found [here](https://json-schema.org/understanding-json-schema/reference/generic.html#constant-values).

Literal types are primitive types that can have one possible value.

**OpenAPI**

```jsonc
{
  // ...
  "components": {
    "schemas": {
      "NamedLiteral": {
        "type": "string", // Optional, can be ommited
        "const": "Cat"
      }
    }
  }
}
```

**Output**

```ts
export type NamedLiteral = 'Cat';
```

## enum

Enums are types, for which you have to pick one from a finite set of possible values.

While OpenAPI allows anything to go in the `enum` array, Typescript doesn't allow this for `enum` types. The [OpenAPI validator](OpenAPI-Validator) will enforce that enum values are of either `string` or `number` type.

**OpenAPI**

```jsonc
{
  // ...
  "components": {
    "schemas": {
      "NamedEnum": {
        "type": "string", // Optional, can be ommited
        "enum": ["Cat", "Dog", "Racoon"]
      }
    }
  }
}
```

**Output**

```ts
export type NamedEnum = 'Cat' | 'Dog' | 'Racoon';
```

## object

Objects are generated as typescript object types, with a finite set of properties. Each property can be of any type listed here.

**OpenAPI**

```jsonc
{
  // ...
  "components": {
    "schemas": {
      "NamedObject": {
        "type": "object",
        // Required fields have to be listed here, default is optional.
        "required": ["stringProperty"],
        // Each property can be of any type listed here.
        "properties": {
          "stringProperty": {
            "type": "string"
          },
          "optionalNumberProperty": {
            "type": "number"
          },
          "arrayProperty": {
            "type": "array",
            "items": {
              "type": "string"
            }
          },
          // Preferred way of referencing other complex structures
          "refProperty": {
            "$ref": "#/components/schemas/NamedReference"
          },
          // You can do this inline, but it's not recommended.
          "nestedProperty": {
            "type": "object",
            "properties": {
              "dontDoThis": {
                "type": "object",
                "properties": {
                  "reallyDontDoThis": {
                    "type": "string"
                  }
                }
              }
            }
          }
        }
      },
      "NamedReference": {
        "type": "object",
        "properties": {
          "foo": {
            "type": "string"
          }
        }
      }
    }
  }
}
```

**Output**

```ts
export type NamedObject = {
  arrayProperty?: string[];
  nestedProperty?: {
    dontDoThis?: {
      reallyDontDoThis?: string;
    };
  };
  optionalNumberProperty?: number;
  refProperty?: NamedReference;
  stringProperty: string;
};
```

## array

Arrays will be turned to regular typescript array types, the item type of this array is described by the `"items"` field. Any valid type listed here can be in the position of `"items"`.

**OpenAPI**

```jsonc
{
  // ...
  "components": {
    "schemas": {
      "NamedArray": {
        "type": "array", // Optional
        "items": {
          "type": "number"
        }
      }
    }
  }
}
```

**Output**

```ts
export type NamedArray = number[];
```

## tuple

> **WARNING**: This is a standard json schema feature that is not supported by the OpenAPI spec (yet). **Use it with caution**. Documentation can be found [here](https://json-schema.org/understanding-json-schema/reference/array.html#tuple-validation).

Tuples are fixed-length arrays, where you can type each item separately.

**OpenAPI**

```jsonc
{
  // ...
  "components": {
    "schemas": {
      "NamedTuple": {
        // Optional
        "type": "array",
        // This means a tuple with 3 items.
        // each item will be typed according to the schema at the appropriate index.
        "prefixItems": [
          {
            "type": "number"
          },
          {
            "type": "string"
          },
          {
            "type": "boolean"
          }
        ],
        // This is the only way to make tuple items required.
        // The value 2 here means, that the first 2 elements are required, the rest is optional.
        "minItems": 2,
        // Items will be ignored by the generators, but it's best to explicitly
        // say there will be no other items other than "prefixItems"
        "items": false
      }
    }
  }
}
```

**Output**

```ts
export type NamedTuple = [number, string, boolean?];
```

## record

Records are objects with an unknown amount of `"string"` fields, where each field has to conform to he same type. Any type listed here can be in the position of `"additionalProperties"`.

**OpenAPI**

```jsonc
{
  // ...
  "components": {
    "schemas": {
      "NamedRecord": {
        "type": "object", // Optional
        "additionalProperties": {
          "type": "boolean"
        }
      }
    }
  }
}
```

**Output**

```ts
export type NamedRecord = Record<string, boolean>;
```

## union type

Union types are the only sustainable way of describing polymorphism with OpenAPI. The generator can deal with 2 types of union type:

- `"discriminator"` field is present, in this case all type alternatives must be of `"object"` type, or must be another union type where the `"discriminator"` field is present.
- `"discriminator"` field is not present, in this case types can be primitive types (`"string"`, `"number"` or `"boolean"`)

### union without "discriminator"

**OpenAPI**

```jsonc
{
  // ...
  "components": {
    "schemas": {
      "NamedPrimitiveUnion": {
        "oneOf": [
          {
            "type": "number"
          },
          {
            "type": "string"
          },
          {
            "type": "boolean"
          }
        ]
      }
    }
  }
}
```

**Output**

```ts
export type NamedPrimitiveUnion = number | string | boolean;
```

### union with "discriminator"

- The `"oneOf"` field must be a list of references (no inline schemas will be accepted)
- The contents of the `"discriminator"` field must match the contents of the `"oneOf"` field.
- All fields defined in the leaf types that match the name of the discriminator field (`"propertyName"`), will be ignored in favor of the discriminator.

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

The union type:

```ts
export type NamedUnion = NamedUnionLeaf1 | NamedUnionLeaf2;
```

The leaf types:

```ts
export type NamedUnionLeaf1 = {
  type: 'NamedUnionLeaf1';
  namedUnionLeaf1Property?: string;
};

export type NamedUnionLeaf2 = {
  type: 'NamedUnionLeaf2';
  namedUnionLeaf2Property?: number;
};
```

## intersection type

Intersection types create a combined type from multiple types. Be careful when using this, as you can very easly create nonsensical types such as `string & boolean`, which typescript will infer as `never`, since you cannot make an expression that satisfies both of these types.

**OpenAPI**

```jsonc
{
  // ...
  "components": {
    "schemas": {
      "NamedIntersection": {
        "type": "object",
        "allOf": [
          {
            "type": "object",
            "properties": {
              "foo": { "type": "string" }
            }
          },
          {
            "type": "object",
            "properties": {
              "bar": { "type": "number" }
            }
          }
        ]
      }
    }
  }
}
```

**Output**

```ts
export type NamedIntersection = {
  foo?: string;
} & {
  bar?: number;
};
```

## documenting types

You can derive documentation from the OpenAPI spec by using the `"description"` and `"deprecated"` fields.

**OpenAPI**

```jsonc
{
  // ...
  "components": {
    "schemas": {
      "DocumentedObject": {
        "description": "This type will be documented",
        "type": "object",
        "properties": {
          "documentedField": {
            "description": "This field will be documented",
            "type": "string"
          },
          "deprecatedField": {
            "deprecated": true,
            "type": "number"
          }
        }
      }
    }
  }
}
```

**Output**

```ts
/**
 * This type will be documented
 */
export type DocumentedObject = {
  /**
   * @deprecated
   */
  deprecatedField?: number;
  /**
   * This field will be documented
   */
  documentedField?: string;
};
```
