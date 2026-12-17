
# PostExecutionRun200Response


## Properties

Name | Type
------------ | -------------
`cached` | boolean
`compileMs` | number
`error` | string
`exitCode` | number
`language` | string
`runMs` | number
`securityMode` | string
`signal` | number
`status` | string
`stderr` | string
`stderrTruncated` | boolean
`stdout` | string
`stdoutTruncated` | boolean
`timedOut` | boolean
`totalMs` | number

## Example

```typescript
import type { PostExecutionRun200Response } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "cached": false,
  "compileMs": 0,
  "error": null,
  "exitCode": 0,
  "language": python,
  "runMs": 20,
  "securityMode": null,
  "signal": null,
  "status": success,
  "stderr": ,
  "stderrTruncated": false,
  "stdout": Hello, UapiPro!
,
  "stdoutTruncated": false,
  "timedOut": false,
  "totalMs": 20,
} satisfies PostExecutionRun200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PostExecutionRun200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


