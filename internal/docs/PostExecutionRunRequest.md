
# PostExecutionRunRequest


## Properties

Name | Type
------------ | -------------
`code` | string
`language` | string
`network` | [PostExecutionRunRequestNetwork](PostExecutionRunRequestNetwork.md)
`packs` | Array&lt;string&gt;
`stdin` | string
`timeoutMs` | number

## Example

```typescript
import type { PostExecutionRunRequest } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "code": name = input()
print(f"Hello, {name}!"),
  "language": python,
  "network": null,
  "packs": ["python-libs"],
  "stdin": UapiPro
,
  "timeoutMs": null,
} satisfies PostExecutionRunRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PostExecutionRunRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


