### Usage
Right-click with any file and select "Format XAML" to format your XAML source code.

![Context Menu](http://i.imgur.com/gCcNuIS.png)

### Special Characters
Special characters (e.g., &) are preserved.

### Whitespace
"Significant whitespace" is respected. In other words, to prevent the rendering of unexpected spaces, newlines will not be added to ```<Run />``` if it is immediately followed by another element. Please note that if you are mixing [inline-level flow content elements](https://docs.microsoft.com/en-us/dotnet/api/system.windows.documents.inline) with other text, you may need to specify ```xml:space="preserve"``` on the parent element in XAML to preserve whitespace properly.
##### Significant Whitespace between \<Run /\>
![Significant Whitespace Example](http://imgur.com/5xhqnM9.png)
```xml
<TextBlock>
    <Run Text="A" />
    <Run Text="B" />
</TextBlock>
```
##### No Whitespace between \<Run /\>
![No Whitespace Example](http://imgur.com/zeYjCRg.png)
```xml
<TextBlock>
    <Run Text="A" /><Run Text="B" />
</TextBlock>
```

### Indentation
XAML Styler respects Visual Studio's indentation settings. You can change these options at **Tools → Options → Text Editor → XAML → Tabs**.

![Visual Studio Tab Settings](http://imgur.com/eed0V0C.png)

### Import/Export Settings
XAML Styler intergrates with Visual Studio's *Import and Export Settings Wizzard*.

![Visual Studio Import/Export Settings](http://imgur.com/ZLC7cYX.png)