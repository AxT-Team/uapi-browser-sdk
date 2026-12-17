
# PostSayingMatch200Response


## Properties

Name | Type
------------ | -------------
`limit` | number
`mode` | string
`query` | string
`results` | [Array&lt;PostSayingMatch200ResponseResultsInner&gt;](PostSayingMatch200ResponseResultsInner.md)
`total` | number

## Example

```typescript
import type { PostSayingMatch200Response } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "limit": null,
  "mode": match,
  "query": null,
  "results": null,
  "total": null,
} satisfies PostSayingMatch200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PostSayingMatch200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


