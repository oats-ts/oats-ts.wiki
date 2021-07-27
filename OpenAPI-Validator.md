# Validator (for OpenAPI)

The OpenAPI valididator takes the output of [OpenAPI reader](OpenAPI-Reader) and checks for semantic errors. This validator will be kept at the minimum, to be the least invasive, but will warn you about common errors with which you could shoot yourself in the foot while you are working on your API definition. You can use it configuration free, so the basic usage is:

```ts
import { validator } from "@oats-ts/openapi-validator";

const openAPIValidator = validator();
```

More docs are coming in order to provide more info on customization.
