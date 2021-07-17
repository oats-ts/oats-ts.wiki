# 🌱 oats

This package aims to provide a solution for generating code from API-describing documents such as OpenAPI or AsyncAPI.

# why?

You might ask, why does this project exists? There are countless OpenAPI generators out there.

My aim with this was to:

- Make any part easy to replace in case it doesn't suit your needs.
- Make the generators provided standard compliant and customizable.
- Make the generated code easy to read.

# example

Here is an example for generating Typescript code from an OpenAPI document. At the time of writing this, these are the only supported formats.

```ts
// Save as generate.ts for example

import { generate } from '@oats-ts/generator'
import { reader } from '@oats-ts/openapi-reader'
import { prettierStringify, writer } from '@oats-ts/typescript-writer'
import { parameterTypes } from '@oats-ts/openapi-parameter-types-generator'
import { types } from '@oats-ts/openapi-types-generator'
import { operations } from '@oats-ts/openapi-operations-generator'
import { nameProvider, OpenAPIGeneratorConfig, singleFile } from '@oats-ts/openapi'

const common: OpenAPIGeneratorConfig = {
  name: nameProvider,
  path: singleFile('src/api.ts'),
}

generate({
    log: true,
    validator: validator(),
    reader: reader({ path: 'my-schema.json' }),
    generators: [
      types({
        ...common,
        documentation: true,
        enums: true,
      }),
      parameterTypes({
        ...common,
        documentation: true,
      }),
      operations({
        ...common,
        validate: true,
        documentation: true,
      }),
    ],
    writer: writer({
      stringify: prettierStringify({ parser: 'typescript' }),
    }),
  })
}
```

Then run it:

```bash
ts-node generate.ts
```

- There is not rigid runner. You run this however you want. You could even write this in JS.
- Each part, like `reader`, `validator`, individual generators, and `writer` has a clear purpose.
- You can replace each, in case the one provided doesn't suit your needs.
- You can add as many extra generators as you wish, this wiki will serve as a great resource.

