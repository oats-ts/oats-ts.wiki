# Writer (for TypeScript)

The typescript writer is the backbone of typescript serialization for OpenAPI generators, and will be for upcoming generators too, that provide typescript-AST based outputs.

## Configuration:

- `stringify(module)` - As the only mandatory parameter, this configurable function's purpose is to turn typescript AST to string. The only out-of-the-box way to do so is using [prettier](https://prettier.io) (examples below).
- `write(path, content)`- (optional) Configurable function for writing the output of stringify to the disk. Can be omitted, but in case you want to configure something low level, this is your chance.
- `purge` - (optonal) In case this flag is `true`, the parent folder of each `module` generated will be deleted (`false` by default). It's useful if your schema changes a lot, and you rename your operations, types etc a lot, which leaves a lot of garbage generation artifacts behind.

## Basic usage

```ts
import { prettierStringify, writer } from "@oats-ts/typescript-writer";
import fs from "fs";
import path from "path";

const typescriptWriter = writer({
  // It's best to reuse the prettier config in your project, and use it here, so formatting is uniform.
  stringify: prettierStringify(
    JSON.parse(fs.readFileSync(path.resolve(".prettierrc"), "utf-8"))
  ),
});
```
