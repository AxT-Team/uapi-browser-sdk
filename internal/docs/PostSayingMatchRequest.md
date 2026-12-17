
# PostSayingMatchRequest


## Properties

Name | Type
------------ | -------------
`category` | string
`limit` | number
`source` | string
`tag` | string
`text` | string

## Example

```typescript
import type { PostSayingMatchRequest } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "category": null,
  "limit": null,
  "source": null,
  "tag": null,
  "text": null,
} satisfies PostSayingMatchRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PostSayingMatchRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


