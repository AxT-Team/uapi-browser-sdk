
# PostTextMarkdownToPdf400ResponseOneOf4

包含不安全链接协议

## Properties

Name | Type
------------ | -------------
`code` | string
`message` | string

## Example

```typescript
import type { PostTextMarkdownToPdf400ResponseOneOf4 } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "code": UNSUPPORTED_MARKDOWN,
  "message": 链接协议仅支持 http、https 或 mailto,
} satisfies PostTextMarkdownToPdf400ResponseOneOf4

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PostTextMarkdownToPdf400ResponseOneOf4
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


