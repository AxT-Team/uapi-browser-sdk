
# GetFoodIngredient200ResponseItemsInner


## Properties

Name | Type
------------ | -------------
`calory` | string
`carbohydrate` | number
`code` | string
`healthLight` | number
`name` | string
`thumbImageUrl` | string
`weight` | string

## Example

```typescript
import type { GetFoodIngredient200ResponseItemsInner } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "calory": 14,
  "carbohydrate": 2.4,
  "code": xiaobaicai,
  "healthLight": 1,
  "name": 小白菜,
  "thumbImageUrl": null,
  "weight": 100,
} satisfies GetFoodIngredient200ResponseItemsInner

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetFoodIngredient200ResponseItemsInner
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


