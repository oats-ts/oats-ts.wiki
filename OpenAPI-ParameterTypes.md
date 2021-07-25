# Parameter types generator

This generator generate typings for 3 of 4 types, the OpenAPI spec allows. The 4th, `"cookie"` parameters are ignored, as these parameters are redundant, and can be described by either one of the other 3, most commonly `"header"` parameters. The recognized 3 parameter kinds are:

- `"path"` - Will be present in the URL, works in combination with the URL templates defined in [Paths Object](https://swagger.io/specification/#paths-object).
- `"query"` - Will be present in the URL as query parameters, after the `?`.
- `"header"` - Will be present in the request headers.

**TODO**: Response headers are currently not typed, in case this is something that you need, leave a comment in [#20](https://github.com/bali182/oats/issues/20).

## Basic usage

The parameter types generator will generate a named Typescript type for each parameter kind (`"path"`, `"query"` and `"header"` respectively). Each [Parameter Object](https://swagger.io/specification/#parameter-object) will be a field in this object. All parameter styles are supported, and the `@oats-ts/openapi-parameter-serialization` library deals with it at runtime.

### Caveats

The `"content"` field in Parameter Objects are not supported (use `"schema"` instead).

If you'd like to use the `"content"` field for describing parameters, you need to write a custom generator, as this cannot be covered by a generic generator, what the `@oats-ts/openapi-parameter-types-generator` package aims to be.

### Configuration:

- `name` - Commonly required among all generators, see [OpenAPI generators](OpenAPI-Generators)
- `path` - Commonly required among all generators, see [OpenAPI generators](OpenAPI-Generators)
- `documentation` - In case `true`, the `description` and `deprecated` fields will be used to generate documentation (if present).

### Example

```ts
import { parameterTypes } from `@oats-ts/openapi-parameter-types-generator`;

const parameterTypesGenerator = parameterTypes({
  name: nameProvider,
  path: byTarget("src/generated"),
  documentation: true,
});
```

## Output

This section will give you examples the outputs you can expect.

## Path parameters

**OpenAPI**

```jsonc
{
  // ...
  "paths": {
    "/path-params/{stringInPath}/{numberInPath}/{booleanInPath}/{enumInPath}": {
      "get": {
        "operationId": "getWithPathParams",
        "parameters": [
          {
            "name": "stringInPath",
            "required": true,
            "in": "path",
            "style": "simple",
            "schema": {
              "type": "string"
            }
          },
          {
            "name": "numberInPath",
            "required": true,
            "in": "path",
            "style": "simple",
            "schema": {
              "type": "number"
            }
          },
          {
            "name": "booleanInPath",
            "required": true,
            "in": "path",
            "style": "simple",
            "schema": {
              "type": "boolean"
            }
          },
          {
            "name": "enumInPath",
            "required": true,
            "in": "path",
            "style": "simple",
            "schema": {
              "type": "string",
              "enum": ["bear", "racoon", "cat"]
            }
          }
        ],
        "responses": {
          "200": {
            "content": {
              "application/json": {
                "schema": {}
              }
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
export type GetWithPathParamsPathParameters = {
  stringInPath: string;
  numberInPath: number;
  booleanInPath: boolean;
  enumInPath: "bear" | "racoon" | "cat";
};
```

## Query parameters

**OpenAPI**

```jsonc
{
  // ...
  "paths": {
    "/query-params": {
      "get": {
        "parameters": [
          {
            "name": "stringInQuery",
            "required": true,
            "in": "query",
            "style": "form",
            "schema": {
              "type": "string"
            }
          },
          {
            "name": "numberInQuery",
            "required": true,
            "in": "query",
            "style": "form",
            "schema": {
              "type": "number"
            }
          },
          {
            "name": "booleanInQuery",
            "required": true,
            "in": "query",
            "style": "form",
            "schema": {
              "type": "boolean"
            }
          },
          {
            "name": "enumInQuery",
            "required": true,
            "in": "query",
            "style": "form",
            "schema": {
              "type": "string",
              "enum": ["bear", "racoon", "cat"]
            }
          }
        ],
        "operationId": "getWithQueryParams",
        "responses": {
          "200": {
            "content": {
              "application/json": {
                "schema": {}
              }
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
export type GetWithQueryParamsQueryParameters = {
  stringInQuery: string;
  numberInQuery: number;
  booleanInQuery: boolean;
  enumInQuery: "bear" | "racoon" | "cat";
};
```

## Header parameters

**OpenAPI**

```jsonc
{
  // ...
  "paths": {
    "/header-params": {
      "get": {
        "parameters": [
          {
            "name": "X-String-In-Headers",
            "required": true,
            "in": "header",
            "style": "simple",
            "schema": {
              "type": "string"
            }
          },
          {
            "name": "X-Number-In-Headers",
            "required": true,
            "in": "header",
            "style": "simple",
            "schema": {
              "type": "number"
            }
          },
          {
            "name": "X-Boolean-In-Headers",
            "required": true,
            "in": "header",
            "style": "simple",
            "schema": {
              "type": "boolean"
            }
          },
          {
            "name": "X-Enum-In-Headers",
            "required": true,
            "in": "header",
            "style": "simple",
            "schema": {
              "type": "string",
              "enum": ["bear", "racoon", "cat"]
            }
          }
        ],
        "operationId": "getWithHeaderParams",
        "responses": {
          "200": {
            "content": {
              "application/json": {
                "schema": {}
              }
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
export type GetWithQueryParamsQueryParameters = {
  stringInQuery: string;
  numberInQuery: number;
  booleanInQuery: boolean;
  enumInQuery: "bear" | "racoon" | "cat";
};
```
