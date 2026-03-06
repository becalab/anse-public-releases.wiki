For MacOS:
open the terminal and `cd` to the directory that the files are unzipped to and `codesign`:

```
cd [username]/[the-folder-where-anse-executables-are-stored]
codesign -f -s - anse-converter anse-importer anse-simulator anse-studio.app
```
or try removing from quarantine
```
xattr -r -d com.apple.quarantine anse-converter anse-importer anse-simulator anse-studio.app
```

---
Double click `anse-studio`. On Windows, opening the application for the first time may take slightly longer than usual.

Once `anse-studio`'s window shows up, click on Open Workspace and select a model folder (any demo model should work).

Click on the `gear icon` located on the bottom left of the application window to open the `settings` tab.

![](settings.png)
Then select the `folder` icon on the right of the `scripts directory path` and point to the folder where the ANSE executables are stored.