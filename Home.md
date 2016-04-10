# Cataloghetor
***

A wannabe full featured audio recordings organizer

## Desiderata
### Basic
More catalog files with different lib? (Lightroom apporach: different catalog with different "raccolte")
Supported files (uncompressed): wav, bwf, aiff, ...  
Supported files (compressed): NONE !!  
Audio playback
Monitor new/deleted files in the library's root  
Catalog audio files by:
* Library (open one library at time)
    * tag
    * photo
    * notes
    + to_be_exported flag
    * geotag [from photo or hand picked from map] (https://www.mapbox.com/ ??)
    * geotag mnemonic?? (i.e., "Malonno" in conjunction of GPS coordinates [or "mnemonic" search can be done with GMaps api? (i.e., "search all recordings near Malonno")])
    * recorder (vendor/model)
    * author
    * date
    * rating (1-5 star)
    * audio:
        * length
        * sample rate
        * # of channel
    * video:
        * scene
        * take
        * roll

You can create more that one library, but only one can be opened. A virtual library, named "Export" is always present. You can populate this lib while browsing the opened lib, simply by clicking on a "flag" in the file details view. This virtual library can be exported in a folder on in a .zip file. During export, a report (.txt or .pdf) with the list of the files and some basic info (customizable???) is generated.
### Extended
* iXML support
* planning ()
* export to SoundCloud
* export to freesound

## Use cases
### Create new lib and import files (1- without file duplication) (TO BE VALIDATED !!)
1. Click "+" button on the "Library" pane.
1. Give a name to the new lib.
1. Select the root folder.
1. The sytem begins to recursively search audio files in this folder and subfolder.
1. Each supported  file is added to the current library DB.

### Create new lib and import files (2- with file duplication) (TO BE VALIDATED !!)
1. Click "+" button on the "Library" pane.
1. Give a name to the new lib.
1. Select the root folder (or autamatically create a root folder in a given global "catalog" folder).
1. Select the files or folder to import in the library.
1. The system copy all the supported audio files in the library root folder and adds file to lib DB.