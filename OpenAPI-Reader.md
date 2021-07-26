# Reader (for OpenAPI)

The OpenAPI reader is capable of reading an OpenAPI 3.x document (either from json or yaml formats), and turning it into a format that [OpenAPI generators](OpenAPI-Generators) can consume. For more info about how readers work, check out the [readers](GeneratorAPI-Readers) page.

The main responsibilities of the OpenAPI reader are the following:

- Read and parse a main document from either the disk or from http.
- Validate if the document is structurally correct (no semantic validation).
- Resolve all references (by possibly reading referenced OpenAPI documents too), replace `$ref`s with fully qualified URIs.
- Build easier to consume structures from the document(s)

## Basic usage

### Configuration

- `path` - The path to your main OpenAPI document, can be either an URI or a local file-system path.
- `resolve` - (optional) A function that takes an URI, reads it's content, and returns an OpenAPI document. Override it in case there is something more to resolve your OpenAPI documents, eg company proxy, authentication, etc.
- `uriManipulator` - (optional) Collection of functions to manipulate URI-s.

### Example

```ts
import { reader } from "@oats-ts/openapi-reader";

const openAPIReader = reader({ path: "kitchenSink.json" });
```

The value returned by the reader when called is wrapped in a `Result` type (more about it on the [generator API](GeneratorAPI) page), looks like this:

```ts
export declare type OpenAPIReadOutput = {
  /** The full URI of the root document */
  documentUri: string;
  /** The root OpenAPI document */
  document: OpenAPIObject;
  /** An URI -> OpenAPI document map. Contains all referenced documents fully resolved. */
  documents: Map<string, OpenAPIObject>;
  /** An object -> URI mapping for all the objects the resolution traversed */
  objectToUri: Map<any, string>;
  /** An URI -> object mapping for all the objects the resolution traversed */
  uriToObject: Map<string, any>;
  /** An object -> name mapping for entites that don't encapsulate their names, eg.: schemas. */
  objectToName: Map<any, string>;
};
```

This is what's being fed to all OpenAPI generators and the validator.
