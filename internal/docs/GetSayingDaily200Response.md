
# GetSayingDaily200Response


## Properties

Name | Type
------------ | -------------
`date` | string
`item` | [GetSayingDaily200ResponseItem](GetSayingDaily200ResponseItem.md)
`mode` | string
`seed` | string

## Example

```typescript
import type { GetSayingDaily200Response } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "date": 2026-12-17,
  "item": null,
  "mode": daily,
  "seed": null,
} satisfies GetSayingDaily200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetSayingDaily200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


