
# GetFoodRecipeDetail200Response


## Properties

Name | Type
------------ | -------------
`category` | string
`cover` | string
`description` | string
`id` | string
`ingredients` | Array&lt;string&gt;
`rating` | string
`steps` | [Array&lt;GetFoodRecipeDetail200ResponseStepsInner&gt;](GetFoodRecipeDetail200ResponseStepsInner.md)
`title` | string

## Example

```typescript
import type { GetFoodRecipeDetail200Response } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "category": 家常菜,
  "cover": null,
  "description": 一道看似很简单的菜式……,
  "id": xcf:104493058,
  "ingredients": null,
  "rating": 8.0,
  "steps": null,
  "title": 超嫩滑的番茄炒蛋,
} satisfies GetFoodRecipeDetail200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetFoodRecipeDetail200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


