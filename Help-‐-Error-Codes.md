Look up the error code to identify and solve the problem

# Error Codes:

## #1: Error accessing media file
**Root of problem**: The original file is not accessable.

**How to solve**: 
* Make sure the file is still in the same directory and has the same name.
* If the file lives on an external or in a network drive, make sure the drive is properly connected.
* If the the solutions aboe dont work, try removing the item from MyMedia and importing it again.

## #4: Could not access file
**Root of problem**: MyMedia does not have permissions to access the selected file.
MyMedia ask to access file from specific folders when accessing them for the first time. If you accidential selected "Don't Allow" you can enable the folder again in the settings.

**How to solve**:  
1. Open the macOS Settings app.
2. Go to: Privacy & Security -> File & Folders -> MyMedia
3. Enable all folders 

## #5: No <Metadata Type> found in metadata.
**Root of problem**: To function correcty, MyMedia requires some metadata when importing.

**How to solve**: The Error message tells you which metadata is needed. Please add the metadata with your preffered method and try again. 

Also see [Tagging](https://github.com/photangralenphie/MyMedia/wiki/Tagging)

## #7: No metadata found in file: <File Name> Please add metadata before importing.
**Root of problem**: MyMedia works offline and needs metadata to display. The metadata needs to be embedded in the original file. 

**How to solve**: Embed some metadata. I reccomend using [Subler](https://github.com/SublerApp/Subler). 

See [Tagging](https://github.com/photangralenphie/MyMedia/wiki/Tagging)