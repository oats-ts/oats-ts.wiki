The OpenAPI workflow is getting close to ready. OpenAPI is the first (and currently only) supported workflow.

# Example

Here is a minimal example for generating Typescript code from an OpenAPI document.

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
