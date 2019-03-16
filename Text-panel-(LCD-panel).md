# Text panel (LCD panel) 

https://steamcommunity.com/sharedfiles/filedetails/?id=360966557

|Fields|Description|
|:--|:--|
|bool WritePublicText(String value, bool append = false)|writes value to the public text field.<br>If append is true then the value is appended to the end of the current text.|
|String GetPublicText()|returns the current content of the public text field.|
|bool WritePublicTitle(String value, bool append = false)|sets the public title to value.<br>If append is true then the value is appended to the end of the current title.|
|String GetPublicTitle()|returns the current public title.|
|void AddImageToSelection(String id)|adds an image/texture to the end of the list of selected textures.<br>If no image/texture with the name id exists the texture ´Offline´ is added instead.|
|void AddImagesToSelection(List<String> ids)|adds the images/textures to the end of the list of selected textures.<br>If no image/texture with the name id exists the texture ´Offline´ is added instead.|
|void ShowPublicTextOnScreen()|enables the text to be shown.|
|void ShowTextureOnScreen()|enables the textures to be shown.|

|Actions|Description|
|:--|:--|
|OnOff|Toggle block On/Off|
|OnOff_On|Toggle block On|
|OnOff_Off|Toggle block Off|
|UseConveyor|Use Conveyor System On/Off|


|Terminal properties|Type|Description|
|:--|:--|:--|
|FontSize|Single||
|FontColor|Color||
|BackgroundColor|Color||

### How to re-write messages.

example:

```
    IMyTextPanel　panel = GridTerminalSystem.GetBlockWithName("Text Panel 1") as IMyTextPanel;

    string text = panel.GetPublicText();

    panel.WritePublicText(text, false);
    Panel.WritePublicText("hoge\n", true);
```