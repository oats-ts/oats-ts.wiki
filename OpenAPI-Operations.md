# Operations generator

Operations represent the actuall HTTP requests you can make against the API defined by the OpenAPI document you are generating for.

## Basic usage

The operations generator will generate a named functions for each operation, and supporting types/values.

### Configuration:

- `name` - Commonly required among all generators, see [OpenAPI generators](OpenAPI-Generators)
- `path` - Commonly required among all generators, see [OpenAPI generators](OpenAPI-Generators)
- `documentation` - In case `true`, the `description` and `deprecated` fields will be used to generate documentation (if present).
- `validate` - If `true` validators will be generated for the response bodies, otherwise responses will be trusted as is.

### Example:

```ts
import { operations } from `@oats-ts/openapi-operations-generator`;

const operationsGenerator = operations({
  name: nameProvider,
  path: byTarget("src/generated"),
  documentation: true,
  validate: true,
});
```

## Output

There are multiple outputs to be aware of, for each we are going to use this example, as it has the combination of all possible operation elements:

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

## Operation function

The main output is a simple function which can perform a parameterized request, and looks like this for he operation above:

```ts
export async function sampleOperation(
  input: SampleOperationInput,
  config: RequestConfig
): Promise<SampleOperationResponse> {
  return execute(
    {
      url: joinUrl(
        config.baseUrl,
        sampleOperationPathSerializer(input.path),
        sampleOperationQuerySerializer(input.query)
      ),
      method: "post",
      body: await config.serialize(input.contentType, input.body),
      headers: {
        ...sampleOperationHeadersSerializer(input.headers),
        "content-type": input.contentType,
      },
    },
    config,
    sampleOperationExpectations
  );
}
```

An example on how to use this used with the built in request config based on `fetch` (also available based on `node-fetch`):

```ts
import {
  body,
  headers,
  mimeType,
  statusCode,
  serialize,
  request,
} from "@oats-ts/http/lib/fetch";
// import the same from "@oats-ts/http/lib/node-fetch" if you are on node

// In an async context:
const response = await sampleOperation(
  {
    body: { booleanProperty: true, numberProperty: 1, stringProperty: "hi" },
    mimeType: "application/json",
    headers: { "X-Header-Param": "hi" },
    path: { pathParam: "foo" },
    query: { queryParam: "test" },
  },
  {
    baseUrl: "http://localhost:3000",
    body,
    headers,
    mimeType,
    statusCode,
    serialize,
    validate,
    // For the fetch you can override almost any field in the RequestInit.
    request: request(),
  }
);
```

Let's take a look at each individual part of this!

## Parameters

Each generated function will have at most 2 parameters. It will always take the `config` parameter, and in case it has any configurable inputs, like query, path, header parameters, or a request body, it will also take the `input` object as it's parameter, which is defined for each operation individually.

## Operation input

The operation input represents any input the operation takes (query, path or header parameters, and request body). The generated input-type will look like this for the example operation:

```ts
type _SampleOperationInput<MimeType extends string, Body> = {
  headers: SampleOperationHeaderParameters;
  query: SampleOperationQueryParameters;
  path: SampleOperationPathParameters;
  mimeType: MimeType;
  body: Body;
};

export type SampleOperationInput =
  | _SampleOperationInput<"application/json", NamedSimpleObject>
  | _SampleOperationInput<"text/plain", string>;
```

Notice that in our example we have 2 possible request bodies, one with a mime-type `application/json` and one with `text/plain`.

In type `_SampleOperationInput` fields `headers`, `query` and `path` reference types defined by [parameter types generator](OpenAPI-ParameterTypes). `mimeType` represents the possible mime types the request body accepts, and `body` the request bodies that pair with given mime-types (exact types generated by [types generator](OpenAPI-ParameterTypes)).

The `SampleOperationInput` creates a union of all the possible versions of `_SampleOperationInput` that the operation accepts. A value that satisfies this type is what is required as `input` for the operation function.

In case you have a single request body:

```jsonc
{
  //... all the same structure
  "requestBody": {
    "content": {
      "application/json": {
        "schema": {
          "$ref": "#/components/schemas/NamedSimpleObject"
        }
      }
    }
  }
}
```

The input type would be simpler as well:

```ts
export type SampleOperationInput = {
  headers: SampleOperationHeaderParameters;
  query: SampleOperationQueryParameters;
  path: SampleOperationPathParameters;
  mimeType: "application/json";
  body: NamedSimpleObject;
};
```

## RequestConfig

This type lets you configure everything step of how your request is executed, so you can use your favourite request library, or use one shipped which is written based on `fetch` and `node-fetch`.

The config type looks like this:

```ts
export declare type RequestConfig<R = unknown, V = unknown> = {
  baseUrl: string;
  request(request: HttpRequest): Promise<R>;
  serialize(contentType: string, body: any): Promise<any>;
  statusCode(response: R): Promise<number>;
  mimeType(response: R): Promise<string>;
  body(response: R, mimeType: string): Promise<unknown>;
  headers(response: R): Promise<HttpHeaders>;
  validate(body: unknown, validator: V): void;
};
```

## Response

The response will be returned wrapped in `Promise`, this is the most standard way of representing a future value. Let's take a look at the actual returned data you get once the `Promise` resolves.

```ts
import { HttpResponse } from "@oats-ts/http";

export type SampleOperationResponse =
  | HttpResponse<NamedComplexObject, 200, "application/json">
  | HttpResponse<string, 201, "text/plain">;
```

Since in the sample we have multiple responses with different status codes, these would be very difficult to reasonably distingish. For this reason the `HttpResponse` type is used from the `@oats-ts/http` helper package that looks like this:

```ts
export declare type HttpResponse<
  Body = any,
  Status = any,
  MimeType extends string = any
> = {
  url: string;
  body: Body;
  statusCode: Status;
  headers: HttpHeaders;
  mimeType: MimeType;
};
```

The `mimeType` and `statusCode` fields act as a discriminator for the response type, but in case you define a single mime type per status code, you can use `statusCode` on it's own as the discriminator for the response.

**IMPORTANT**: Each response defined as a response are returned as a resolving `Promise`. Even though the convention is to treat status codes in the `400`-`500` range as errors, there is no way to get typed rejections/throws in typescript, so the best way is to keep all the type information, and let you, the user decide what to do with these.

The only time you can expect a rejection, is when the server returns something unexpected (not described by your OpenAPI definition). This is something that you should catch early and fix during development, or hide on purpose.
