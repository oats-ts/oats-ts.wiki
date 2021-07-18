# Readers

Readers are the first step of code generation, and are represented by the `ContentReader` type, that looks like this:

```ts
export type ContentReader<R> = () => Promise<Result<R>>;
```

Since readers don't take parameters, the easiest way to take parameters, is currying. A very simple reader that reads a file and returns it's content as a string:

```ts
import { promises as fs } from "fs";
import { resolve } from "path";

export const myReader =
  (path: string): ContentReader<string> =>
  async () => {
    const fullPath = resolve(path);
    try {
      const data = await fs.readFile(fullPath, { encoding: "utf-8" });
      return { data, isOk: true, issues: [] };
    } catch (e) {
      return {
        isOk: false,
        issues: [
          {
            message: `Error while reading "${fullPath}": ${error.message}`,
            path: "",
            severity: "error",
            type: "other",
          },
        ],
      };
    }
  };
```

Which then can be used like:

```ts
import { generate } from "@oats-ts/generator";

generate({
  reader: myReader("foo.json"),
  //...
});
```
