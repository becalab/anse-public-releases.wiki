1. The [latest version](https://github.com/becalab/anse-public-releases/releases/latest) of ANSE can be downloaded from the [Release](https://github.com/becalab/anse-public-releases/releases) page.
    + Download the version for your Operating System under `Assets` section (e.g., if windows, `anse-public-release-win-x64.zip`).
2. Unzip the files into a **local** directory. 
    + Avoid `spaces` in the directory path
    + Avoid Unzipping into a cloud-synced folder such as OneDrive, iCloud or Google Drive.
3. ANSE is portable, no installation is required.
    - Users may need to adjust the Windows security settings to allow the app to launch. In most cases, admin rights are not required. 
    - For MacOS, open the terminal and `cd` to the directory that the files are unzipped to and `sign`:
        ```
        cd [username]/[the-folder-where-anse-executables-are-stored]
        codesign -f -s - anse-converter anse-importer anse-simulator anse-studio.app
        ```
        or try removing from quarantine
        ```
        xattr -r -d com.apple.quarantine anse-converter anse-importer anse-simulator anse-studio.app
        ```