Creating a NotionClient is simple, just pass an integration token and you're good to go. 

## Creating a NotionClient Object

Swift:
```swift
let client = NotionClient.init(token: "NOTION_INTEGRATION_TOKEN")
```

Objective-C:
```objectivec
NotionClient *client = [NotionClient clientWithToken:@"NOTION_INTEGRATION_TOKEN"];
```