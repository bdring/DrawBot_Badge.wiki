## Filenames

There are restrictions to the characters you can use in filenames. This is due to the way Grbl processes incoming serial data. **Please only use letters and numbers and underscore only.**

I hope to remove this restriction in the future, but for now it was way easier to stick to the Grbl way.

## Running files from serial port

With the card installed... 
* Send $FM to mount the card.
* Send $F to list the files on the card. Each file will print like this...[FILE:/FOO.NC|SIZE:29547]
* Send $F=filename to run the file. Be sure to include all folder information. In the example above, you would sent $F=/FOO.NC

## Running files from the WebUI

The WebUI has a panel like the one below. Click 
* Refresh to show the files
* Click on the play button to run a file.

![](http://www.buildlog.net/blog/wp-content/uploads/2018/09/esp3d_sd_pnl.png)






