
# PostImageMatting200Response


## Properties

Name | Type
------------ | -------------
`format` | string
`height` | number
`imageBase64` | string
`imageName` | string
`mattingMs` | number
`model` | string
`output` | string
`width` | number

## Example

```typescript
import type { PostImageMatting200Response } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "format": png,
  "height": 800,
  "imageBase64": null,
  "imageName": demo_input.png,
  "mattingMs": 412.5,
  "model": u2net,
  "output": cutout,
  "width": 800,
} satisfies PostImageMatting200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PostImageMatting200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


