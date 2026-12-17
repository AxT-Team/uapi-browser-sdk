
# GetFoodRecipe200Response


## Properties

Name | Type
------------ | -------------
`count` | number
`items` | [Array&lt;GetFoodRecipe200ResponseItemsInner&gt;](GetFoodRecipe200ResponseItemsInner.md)
`keyword` | string

## Example

```typescript
import type { GetFoodRecipe200Response } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "count": 20,
  "items": null,
  "keyword": 番茄炒蛋,
} satisfies GetFoodRecipe200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetFoodRecipe200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


