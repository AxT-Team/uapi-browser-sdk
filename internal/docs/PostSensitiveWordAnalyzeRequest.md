
# PostSensitiveWordAnalyzeRequest


## Properties

Name | Type
------------ | -------------
`keyword` | string
`keywords` | Array&lt;string&gt;

## Example

```typescript
import type { PostSensitiveWordAnalyzeRequest } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "keyword": 喵,
  "keywords": ["示例关键词1","示例关键词2"],
} satisfies PostSensitiveWordAnalyzeRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PostSensitiveWordAnalyzeRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


