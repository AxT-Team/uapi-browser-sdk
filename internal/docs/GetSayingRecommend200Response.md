
# GetSayingRecommend200Response


## Properties

Name | Type
------------ | -------------
`item` | [GetSayingDaily200ResponseItem](GetSayingDaily200ResponseItem.md)
`mode` | string
`scene` | [GetSayingRecommend200ResponseScene](GetSayingRecommend200ResponseScene.md)
`seed` | string

## Example

```typescript
import type { GetSayingRecommend200Response } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "item": null,
  "mode": recommend,
  "scene": null,
  "seed": null,
} satisfies GetSayingRecommend200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetSayingRecommend200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


