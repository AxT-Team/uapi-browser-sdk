
# GetGithubUser400ResponseOneOf

参数组合冲突

## Properties

Name | Type
------------ | -------------
`code` | string
`error` | string

## Example

```typescript
import type { GetGithubUser400ResponseOneOf } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "code": INVALID_PARAMETER,
  "error": 传了 org 时，activity_scope 只能传 organization,
} satisfies GetGithubUser400ResponseOneOf

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetGithubUser400ResponseOneOf
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


