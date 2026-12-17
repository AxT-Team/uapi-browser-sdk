
# GetSayingMoment200Response


## Properties

Name | Type
------------ | -------------
`currentTime` | string
`item` | [GetSayingDaily200ResponseItem](GetSayingDaily200ResponseItem.md)
`mode` | string
`seed` | string
`timeSegment` | string

## Example

```typescript
import type { GetSayingMoment200Response } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "currentTime": null,
  "item": null,
  "mode": moment,
  "seed": null,
  "timeSegment": null,
} satisfies GetSayingMoment200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetSayingMoment200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


