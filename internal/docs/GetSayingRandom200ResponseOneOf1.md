
# GetSayingRandom200ResponseOneOf1

包装对象。外层字段随 mode 不同而不同，语录本体统一放在 item 中。

## Properties

Name | Type
------------ | -------------
`currentTime` | string
`date` | string
`item` | [GetSayingRandom200ResponseOneOf1Item](GetSayingRandom200ResponseOneOf1Item.md)
`mode` | string
`scene` | [GetSayingRandom200ResponseOneOf1Scene](GetSayingRandom200ResponseOneOf1Scene.md)
`seed` | string
`timeSegment` | string

## Example

```typescript
import type { GetSayingRandom200ResponseOneOf1 } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "currentTime": 2026-06-25T13:57:33+08:00,
  "date": 2026-06-25,
  "item": null,
  "mode": daily,
  "scene": null,
  "seed": daily20260625-,
  "timeSegment": noon,
} satisfies GetSayingRandom200ResponseOneOf1

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetSayingRandom200ResponseOneOf1
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


