
# PostExecutionRunRequestNetwork

沙盒的网络访问策略。未提供时默认采用 offline 断网模式。

## Properties

Name | Type
------------ | -------------
`allowHosts` | Array&lt;string&gt;
`allowPorts` | Array&lt;number&gt;
`mode` | string

## Example

```typescript
import type { PostExecutionRunRequestNetwork } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "allowHosts": null,
  "allowPorts": null,
  "mode": null,
} satisfies PostExecutionRunRequestNetwork

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PostExecutionRunRequestNetwork
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


