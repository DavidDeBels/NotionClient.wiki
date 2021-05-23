# Working with Rich Text

Many places in Notion such as text blocks, titles, database text properties, etc use rich text. This is what allows a single text block to contain multiple colors, styling options, mentions to users or pages and even inline equations. Reading and writing rich text is supported in the Notion API but its JSON format is rather complex. Rather than reading or writing a single string, every rich text consists of an array of objects that each represent a piece of text with styling different that what is before and after it.

Let's say for example we have the text that says: "**This** _is_ **rich** _text_". That means we need 4 different parts to represent the rich text object, because "This" is in bold, then "is" is in italics, "rich" is in bold again and "text" back in italics. The same applies for mentions and inline equations, where each mention and equation is also a separate part.

NotionClient tries to simplify this as much as possible by use of the text part objects. There are 3 different objects you can use: NotionRichText, NotionMention and NotionEquation. Each of these has convenience initializers to quickly create these objects for the most common use cases. Just create an array containing any combination of these 3 objects to create a rich text object.

## NotionRichText

The NotionRichText object allows you to quickly create stylized text parts. Of course it is also possible to read or modify these values after the object has been created.

### Plain text

Swift:
```swift
NotionRichText.text("This is regular plain text")
```

Objective-C:
```objectivec
[NotionRichText textWithContent:@"This is regular plain text"];
```

### Text with colors

Swift:
```swift
NotionRichText.text("This is blue text", color: .blue)
```

Objective-C:
```objectivec
[NotionRichText textWithContent:@"This is red text" color:NotionColorRed];
```

### Text with a link

Swift:
```swift
NotionRichText.text("This is a link to Google", URL: URL.init(string: "https://google.com"))
```

Objective-C:
```objectivec
[NotionRichText textWithContent:@"This is a link to Apple" URL:[NSURL URLWithString:@"https://www.apple.com/"]];
```

### Text with multiple styling options

Swift:
```swift
NotionRichText.text("This text is has a orange background, is in bold, italic & underlined", URL: nil, color: .orangeBackground, bold: true, italic: true, underline: true, strikethrough: false, code: false)
```

Objective-C:
```objectivec
[NotionRichText textWithContent:@"This text is has a green background, is in bold, italic & underlined" URL:nil color:NotionColorGreenBackground bold:YES italic:YES underline:YES strikethrough:NO code:NO];
```

## NotionMention

The NotionMention object allows you to quickly mention a user, page, database or date.

### Mention a user

Swift:
```swift
NotionMention.mention(userId: "SOME_USER_ID")
```

Objective-C:
```objectivec
[NotionMention mentionWithUserId:@"SOME_USER_ID"];
```

### Mention a page

Swift:
```swift
NotionMention.mention(pageId: "SOME_PAGE_ID")
```

Objective-C:
```objectivec
[NotionMention mentionWithPageId:@"SOME_PAGE_ID"];
```

### Mention a database

Swift:
```swift
NotionMention.mention(databaseId: "SOME_DATABASE_ID")
```

Objective-C:
```objectivec
[NotionMention mentionWithDatabaseId:@"SOME_DATABASE_ID"];
```

### Mention a date

Swift:
```swift
NotionMention.mention(date: NotionDate.date(NSDate.now, includeTime: true))
```

Objective-C:
```objectivec
[NotionMention mentionWithDate:[NotionDate date:[NSDate now] includeTime:YES]];
```

## NotionEquation

The NotionEquation object allows you to quickly create an inline equation. Make sure to always properly escape the \.

### Equation

Swift:
```swift
NotionEquation.equation(expression: "\\frac{{ - b \\pm \\sqrt {b^2 - 4ac} }}{{2a}}")
```

Objective-C:
```objectivec
[NotionEquation equationWithExpression:@"\\frac{{ - b \\pm \\sqrt {b^2 - 4ac} }}{{2a}}"];
```

## Everything Together

Blocks or database properties that use rich text expect an array of text parts. Simply build an array with any combination of the above examples to create a rich text object. Below is a complex example that contains text with multiple styling options, links, mentions and equations:

Swift:
```swift
let parts = [
    NotionRichText.text("This is "),
    NotionRichText.text("an example of ", color: .green),
    NotionRichText.text("multiple rich text parts ", URL: nil, color: .gray, bold: true, italic: false, underline: false, strikethrough: false, code: false),
    NotionRichText.text("which contains ", color: .blueBackground),
    NotionRichText.text("links", URL: URL.init(string: "https://notion.so")),
    NotionRichText.text(", mentions "),
    NotionMention.mention(date: NotionDate.date(NSDate.now, includeTime: false)),
    NotionRichText.text(" and even an equation "),
    NotionEquation.equation(expression: "{ a^2 + b^2 = c^2 }")
]
```

Objective-C:
```objectivec
NSArray *parts = @[
    [NotionRichText textWithContent:@"This is"],
    [NotionRichText textWithContent:@"an example of " color:NotionColorGreen],
    [NotionRichText textWithContent:@"multiple rich text parts " URL:nil color:NotionColorGray bold:YES italic:NO underline:NO strikethrough:NO code:NO],
    [NotionRichText textWithContent:@"which contains " color:NotionColorBlueBackground],
    [NotionRichText textWithContent:@"links" URL:[NSURL URLWithString:@"https://notion.so"]],
    [NotionRichText textWithContent:@", mentions "],
    [NotionMention mentionWithDate:[NotionDate date:[NSDate now] includeTime:NO]],
    [NotionRichText textWithContent:@" and even an equation "],
    [NotionEquation equationWithExpression:@"{ a^2 + b^2 = c^2 }"]
];
```