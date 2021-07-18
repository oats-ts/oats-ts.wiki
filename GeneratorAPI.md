# Generator API

The generator API allows you to create 4 step code generators from any source. Steps are the following:

- **_Read_** - read the raw input and do any transformation on it, that are necessary for the next step. Resolve references, ensure structure is correct, etc.
- **_Validate_** - ensure the result of the **_Read_** step is semantically correct. In case of OpenAPI for example many valid OpenAPI documents are completely useless for code generation, this step aims to notify the user about possible issues.
- **_Generate_** - create in memory representation of the desired code (in case of the provided generators it's typescript AST) from the validated **_Read_** result
- **_Write_** - write the output of the output of the **_Generate_** step to disk. Perform any formatting and restructuring here.

Each of the above steps can run asyncronously and return a `Promise` of a generic `Result<T>` type, that looks like this:

```ts
export type Result<T> = {
  issues: Issue[];
  isOk: boolean;
  data?: T;
};
```

- `issues` - a possibly 0 length array of issues that have been discovered during the step.
- `isOk` - flag determining if the result (despite the issues possibly present) is ready for the next step or not. In case it's `true`, the next step will consume `data`, in case `false` the generator will stop and report the issues if logging is on.
- `data` - the data produced by this step.

Read about the individual steps in more detail, by choosing one from the menu!
