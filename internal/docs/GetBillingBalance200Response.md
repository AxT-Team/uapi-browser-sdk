
# GetBillingBalance200Response


## Properties

Name | Type
------------ | -------------
`accountId` | number
`activeQuotaBuckets` | number
`authenticated` | boolean
`balance` | number
`balanceFallback` | boolean
`balanceLimit` | number
`balanceRemaining` | number
`creditsLimit` | number
`creditsRemaining` | number
`creditsUsed` | number
`currency` | string
`defaultStopOnEmpty` | boolean
`limits` | [Array&lt;GetBillingBalance200ResponseLimitsInner&gt;](GetBillingBalance200ResponseLimitsInner.md)
`quotaBuckets` | [Array&lt;GetBillingBalance200ResponseQuotaBucketsInner&gt;](GetBillingBalance200ResponseQuotaBucketsInner.md)
`quotaLimit` | number
`quotaRemaining` | number
`quotaResetAt` | string
`quotaUsed` | number
`quotaWindowSeconds` | number
`source` | string
`unit` | string
`visitorQuotaLimit` | number
`visitorQuotaRemaining` | number
`visitorQuotaResetAt` | string
`visitorQuotaUsed` | number

## Example

```typescript
import type { GetBillingBalance200Response } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "accountId": null,
  "activeQuotaBuckets": null,
  "authenticated": null,
  "balance": null,
  "balanceFallback": null,
  "balanceLimit": null,
  "balanceRemaining": null,
  "creditsLimit": null,
  "creditsRemaining": null,
  "creditsUsed": null,
  "currency": null,
  "defaultStopOnEmpty": null,
  "limits": null,
  "quotaBuckets": null,
  "quotaLimit": null,
  "quotaRemaining": null,
  "quotaResetAt": null,
  "quotaUsed": null,
  "quotaWindowSeconds": null,
  "source": null,
  "unit": null,
  "visitorQuotaLimit": null,
  "visitorQuotaRemaining": null,
  "visitorQuotaResetAt": null,
  "visitorQuotaUsed": null,
} satisfies GetBillingBalance200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetBillingBalance200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


