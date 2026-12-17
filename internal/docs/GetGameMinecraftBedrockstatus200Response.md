
# GetGameMinecraftBedrockstatus200Response


## Properties

Name | Type
------------ | -------------
`edition` | string
`gamemode` | string
`ip` | string
`latencyMs` | number
`maxPlayers` | number
`motdClean` | string
`motdHtml` | string
`online` | boolean
`players` | number
`port` | number
`portV4` | number
`portV6` | number
`protocol` | number
`serverGuid` | string
`subMotdClean` | string
`subMotdHtml` | string
`version` | string

## Example

```typescript
import type { GetGameMinecraftBedrockstatus200Response } from 'uapi-browser-sdk-browser'

// TODO: Update the object below with actual values
const example = {
  "edition": MCPE,
  "gamemode": Survival,
  "ip": 139.99.123.79,
  "latencyMs": 238,
  "maxPlayers": 15059,
  "motdClean": 🌧 SKYBLOCK & ONEBLOCK ⛈,
  "motdHtml": 🌧 SKYBLOCK &amp; ONEBLOCK ⛈,
  "online": true,
  "players": 5059,
  "port": 19132,
  "portV4": 19132,
  "portV6": 19132,
  "protocol": 2168,
  "serverGuid": 12484560144851717283,
  "subMotdClean": C,
  "subMotdHtml": C,
  "version": 1.26.44,
} satisfies GetGameMinecraftBedrockstatus200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetGameMinecraftBedrockstatus200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


