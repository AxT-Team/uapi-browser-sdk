
# GetBillingBalance200ResponseLimitsInner


## Properties

Name | Type
------------ | -------------
`limit` | number
`name` | string
`remaining` | number
`resetAfterSeconds` | number
`resetAt` | string
`unit` | string
`used` | number
`windowSeconds` | number

## Example

```typescript
import type { GetBillingBalance200ResponseLimitsInner } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "limit": null,
  "name": null,
  "remaining": null,
  "resetAfterSeconds": null,
  "resetAt": null,
  "unit": null,
  "used": null,
  "windowSeconds": null,
} satisfies GetBillingBalance200ResponseLimitsInner

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetBillingBalance200ResponseLimitsInner
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


