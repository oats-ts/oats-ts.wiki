# Packages

Oats is a collection of many small packages, this page aims to summarize them.

## Common

| Package name               | Type                         | Function                                                                                |
| -------------------------- | ---------------------------- | --------------------------------------------------------------------------------------- |
| @oats-ts/generator         | devDependency                | Contains basic generator harness, logging and types commonly used by all other packages |
| @oats-ts/validators        | devDependency and dependency | Generic purpose, function based validator library                                       |
| @oats-ts/typescript-writer | devDependency                | Common writer step implementation, used by everything that generates typescript         |

## OpenAPI

| Package name                               | Type          | Function                                                                                      |
| ------------------------------------------ | ------------- | --------------------------------------------------------------------------------------------- |
| @oats-ts/openapi                           | devDependency | Contains common types and name/path providers for OpenAPI                                     |
| @oats-ts/openapi-reader                    | devDependency | Reader step, capable of resolving, reading and structurally validating OpenAPI documents      |
| @oats-ts/openapi-validator                 | devDependency | Validator step, capable of semantically validating the OpenAPI reader outputs                 |
| @oats-ts/openapi-types-generator           | devDependency | Generates typescript types for OpenAPI schemas                                                |
| @oats-ts/openapi-type-guards-generator     | devDependency | Generates type guards for OpenAPI schemas                                                     |
| @oats-ts/openapi-validators-generator      | devDependency | Generates validators (based on @oats-ts/validators) for OpenAPI schemas                       |
| @oats-ts/openapi-operations-generator      | devDependency | Generates functions capable of executing OpenAPI operations (http requests)                   |
| @oats-ts/openapi-parameter-types-generator | devDependency | Generates parameter types for OpenAPI parameters                                              |
| @oats-ts/openapi-api-generator             | devDependency | Generates API type/implementation/mock stub for all OpenAPI operations in an OpenAPI document |
| @oats-ts/http                              | dependency    | Runtime package for executing http requests, and related typings                              |
| @oats-ts/openapi-parameter-serialization   | dependency    | Runtime package, containing serializers for all specced OpenAPI parameter formats             |

### Installation

#### Dev dependencies

```bash
npm install --save-dev @oats-ts/generator @oats-ts/openapi @oats-ts/openapi-reader @oats-ts/openapi-validator @oats-ts/openapi-types-generator @oats-ts/openapi-type-guards-generator @oats-ts/openapi-validators-generator @oats-ts/openapi-operations-generator @oats-ts/openapi-parameter-types-generator @oats-ts/openapi-api-generator @oats-ts/typescript-writer
```

#### Runtime dependencies

```bash
npm install --save @oats-ts/validators @oats-ts/http @oats-ts/openapi-parameter-serialization
```

# AsyncAPI

| Package name                                 | Type          | Function                                                                                      |
| -------------------------------------------- | ------------- | --------------------------------------------------------------------------------------------- |
| @oats-ts/asyncapi                            | devDependency | Contains common types and name/path providers for AsyncAPI                                    |
| @oats-ts/asyncapi-reader                     | devDependency | Reader step, capable of resolving, reading and structurally validating AsyncAPI documents     |
| @oats-ts/asyncapi-validator (TODO)           | devDependency | Validator step, capable of semantically validating the AsyncAPI reader outputs (TODO)         |
| @oats-ts/asyncapi-types-generator            | devDependency | Generates typescript types for AsyncAPI schemas                                               |
| @oats-ts/asyncapi-type-guards-generator      | devDependency | Generates type guards for AsyncAPI schemas                                                    |
| @oats-ts/asyncapi-validators-generator       | devDependency | Generates validators (based on @oats-ts/validators) for AsyncAPI schemas                      |
| @oats-ts/asyncapi-ws-channels-generator      | devDependency | Generates code capable of subscribing/publishing to AsyncAPI websocket-based channels         |
| @oats-ts/asyncapi-ws-api-generator           | devDependency | Generates API type/implementation/mock stub for all AsyncAPI channels in an AsyncAPI document |
| @oats-ts/asyncapi-ws-client                  | dependency    | Runtime package for working with websockets                                                   |
| @oats-ts/asyncapi-ws-parameter-serialization | dependency    | Runtime package containing serializers for websocket parameters                               |

### Installation

#### dev dependencies

```bash
npm install --save-dev @oats-ts/generator @oats-ts/asyncapi @oats-ts/asyncapi-reader @oats-ts/asyncapi-types-generator @oats-ts/asyncapi-type-guards-generator @oats-ts/asyncapi-validators-generator @oats-ts/asyncapi-ws-channels-generator @oats-ts/asyncapi-ws-api-generator @oats-ts/typescript-writer
```

#### runtime dependencies

```bash
npm install --save @oats-ts/validators @oats-ts/asyncapi-ws-client @oats-ts/asyncapi-ws-parameter-serialization
```
