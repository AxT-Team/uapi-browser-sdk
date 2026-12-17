
# GetDictionarySuggest200Response


## Properties

Name | Type
------------ | -------------
`count` | number
`query` | string
`suggestions` | [Array&lt;GetDictionarySuggest200ResponseSuggestionsInner&gt;](GetDictionarySuggest200ResponseSuggestionsInner.md)

## Example

```typescript
import type { GetDictionarySuggest200Response } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "count": 3,
  "query": pre,
  "suggestions": [{"word":"prepare","meaning":"v. 准备"},{"word":"present","meaning":"n. 现在；礼物"},{"word":"previous","meaning":"adj. 以前的"}],
} satisfies GetDictionarySuggest200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetDictionarySuggest200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


