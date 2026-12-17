
# GetFoodIngredientDetail200Response


## Properties

Name | Type
------------ | -------------
`appraise` | string
`calory` | string
`caloryKj` | string
`carbohydrate` | string
`code` | string
`fat` | string
`fiberDietary` | string
`gi` | string
`gl` | string
`healthLight` | number
`isLiquid` | boolean
`largeImageUrl` | string
`name` | string
`natrium` | string
`protein` | string
`thumbImageUrl` | string
`units` | [Array&lt;GetFoodIngredientDetail200ResponseUnitsInner&gt;](GetFoodIngredientDetail200ResponseUnitsInner.md)
`weight` | string

## Example

```typescript
import type { GetFoodIngredientDetail200Response } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "appraise": 推荐食用,
  "calory": 14,
  "caloryKj": 59,
  "carbohydrate": 2.4,
  "code": xiaobaicai,
  "fat": 0.3,
  "fiberDietary": 1.1,
  "gi": 15,
  "gl": 0.4,
  "healthLight": 1,
  "isLiquid": false,
  "largeImageUrl": null,
  "name": 小白菜,
  "natrium": 73,
  "protein": 1.5,
  "thumbImageUrl": null,
  "units": null,
  "weight": 100,
} satisfies GetFoodIngredientDetail200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetFoodIngredientDetail200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


