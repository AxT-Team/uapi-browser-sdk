
# GetFoodIngredient200Response


## Properties

Name | Type
------------ | -------------
`count` | number
`items` | [Array&lt;GetFoodIngredient200ResponseItemsInner&gt;](GetFoodIngredient200ResponseItemsInner.md)
`keyword` | string
`totalPages` | number

## Example

```typescript
import type { GetFoodIngredient200Response } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "count": 10,
  "items": null,
  "keyword": 白菜,
  "totalPages": 2,
} satisfies GetFoodIngredient200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetFoodIngredient200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


