
# GetBillingBalance200ResponseQuotaBucketsInner


## Properties

Name | Type
------------ | -------------
`bucketId` | number
`consumedUnits` | number
`expired` | boolean
`expiresAt` | string
`initialUnits` | number
`remainingUnits` | number
`resourceCode` | string
`resourceName` | string

## Example

```typescript
import type { GetBillingBalance200ResponseQuotaBucketsInner } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "bucketId": null,
  "consumedUnits": null,
  "expired": null,
  "expiresAt": null,
  "initialUnits": null,
  "remainingUnits": null,
  "resourceCode": null,
  "resourceName": null,
} satisfies GetBillingBalance200ResponseQuotaBucketsInner

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetBillingBalance200ResponseQuotaBucketsInner
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


