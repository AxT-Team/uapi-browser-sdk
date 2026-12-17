
# PostSayingMatch200ResponseResultsInner


## Properties

Name | Type
------------ | -------------
`item` | [GetSayingDaily200ResponseItem](GetSayingDaily200ResponseItem.md)
`matchedTerms` | Array&lt;string&gt;
`score` | number

## Example

```typescript
import type { PostSayingMatch200ResponseResultsInner } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "item": null,
  "matchedTerms": null,
  "score": null,
} satisfies PostSayingMatch200ResponseResultsInner

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PostSayingMatch200ResponseResultsInner
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


