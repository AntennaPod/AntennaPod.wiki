# Debug Build

We disable logging in release builds. But sometimes we just need a log to find the cause of an issue. This is why this came into existence.

## Get the build

You have two options. Download a pre-compiled, probably outdated build or you can compile it yourself.

The pre-compiled package can be found at https://www.dropbox.com/s/e9hsr39w09jjqkn/antennapod-logging.apk?dl=0<br />
If the issue only occurred recently, please check the build's version. If the build is outdated, you can hit us up on 
[Twitter](https://twitter.com/AntennaPod) or [Google Groups](https://groups.google.com/forum/#!forum/antennapod).

To compile the package yourself, [setup your environment](https://github.com/AntennaPod/AntennaPod/wiki/Building%20AntennaPod) and fetch the code from [here](https://github.com/mfietz/AntennaPod/tree/logcat).

## Install the build

The debug build should not interfere with the release build in any way. There are various ways to get the package onto your phone. First, make sure installation from unknown sources is enabled ([Link](http://www.androidcentral.com/allow-app-installs-unknown-sources))

I usually use AirDroid to get builds on my phone, but any Cloud sync - Dropbox, Google Drive, whatever Microsoft recently bought... - should also work fine. If you have problems, try [this](http://www.cnet.com/how-to/how-to-install-apps-outside-of-google-play/) or google "android manual install app" (or something similar).

## Logging

Well, start the app. You should see "Start Logging" in the drawer. Don't hit it, yet!
First, set the app up. You should probably subscribe to some feed and download some episodes. Use common sense - whatever is required to cause the issue. You also want to check the settings. If you make any "suspicous" settings, make a note and tell me when sending the log.
If you are on Marshmallow (Android 6.x), please check the app has access to external storage. (Android Settings > Apps > ...)
Now you can start logging. Cause the issue. Stop Logging.

You should see a "Sent" dialog. At this point, the log has been written to your file system. Most likely, you want to select your mailing app. Don't forget to tell me about those settings...<br />
You can also upload the log somewhere and send us the link.<br />

At last, you can delete the log manually. Or don't. Whatever.

Good job!