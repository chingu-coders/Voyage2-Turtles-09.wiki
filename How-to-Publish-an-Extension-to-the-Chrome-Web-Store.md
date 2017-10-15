![](Voyage2-Turtles-09/docs/images/webstore1-edited.JPG)Distributing Products Built for Chrome - https://developer.chrome.com/webstore

Go to the [Chrome webstore](https://chrome.google.com/webstore/category/extensions) and sign in using the Google account which you want to associate with the extension. **The Email address for this account will be visible to the world on the extension's detail page.**

Click on the settings icon in the top right hand corner of the screen, and choose ```Developer Dashboard``` from the menu.

![The Chrome Developer Dashboard](https://github.com/chingu-coders/Voyage2-Turtles-09/blob/docs/deployment/docs/images/webstore1-edited.JPG)

Please note:
>_A one-off developer registration fee of US$5.00 is required to verify your account and publish items._

To start adding a new extension, just follow Chrome's instructions, and click the `Add new item` button, then agree to te _Terms of Service_ and _Programme Policies_

Navigate to the root folder for the extension, and create a zip file of all the items and folders which you wish to publish. (You will probably want to exclude most of the items listed in `.gitinore`).

* Chrome asks you to consider including a >well-designed product icon in your manifest
https://developer.chrome.com/extensions/manifest/icons
* Consider updating the version number in the manifest, to reflect the current status of the extension, before uploading.

Once your zip file is complete, click the `Choose file` button and locate the correct file, then click the `Upload` button to upload your zip file to chrome web store.