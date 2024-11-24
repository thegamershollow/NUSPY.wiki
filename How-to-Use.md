To use this tool you need to have the title ID of the game/update/dlc that you want to download, you can easily search for the title ID of games using google or use my website to do so: [thegamershollow.space/wiiu-tdb/](http://thegamershollow.space/wiiu-tdb/). 

to use the script download the latest version from the releases page on the main github, and install the required python modules. 
``` bash 
pip3 install requests colorama
```
then run the script using the following command followed by the title id of the game/update/dlc you would like to download and optionally add the version you would like to download.

``` bash
python3 nuspy.py <title-id> <optional: version>
```

