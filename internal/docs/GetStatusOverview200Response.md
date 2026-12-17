
# GetStatusOverview200Response


## Properties

Name | Type
------------ | -------------
`apiCategories` | Array&lt;object&gt;
`history` | Array&lt;object&gt;
`lastUpdate` | string
`services` | Array&lt;object&gt;
`status` | string
`uptime` | object

## Example

```typescript
import type { GetStatusOverview200Response } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "apiCategories": null,
  "history": null,
  "lastUpdate": null,
  "services": null,
  "status": null,
  "uptime": null,
} satisfies GetStatusOverview200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetStatusOverview200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


