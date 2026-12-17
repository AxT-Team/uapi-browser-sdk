
# GetAiModels200ResponseMeta

列表分页与状态元数据。

## Properties

Name | Type
------------ | -------------
`generatedAt` | string
`hasMore` | boolean
`limit` | number
`page` | number
`returned` | number
`stale` | boolean
`total` | number

## Example

```typescript
import type { GetAiModels200ResponseMeta } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "generatedAt": 2026-08-06T14:42:30Z,
  "hasMore": false,
  "limit": 100,
  "page": 1,
  "returned": 13,
  "stale": false,
  "total": 13,
} satisfies GetAiModels200ResponseMeta

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetAiModels200ResponseMeta
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


