**Play Store Rating is available from version 2.1.5**

It is possible to invite the user to leave a review of your application in the Play Store after he has successfully submitted some feedback.

This invitation will only be showed if:
* The user gave a positive rating (4-5 / 5) the Usabilla feedback form.
* You have enabled this either in the web app, in the form configuration, or by calling  `forom.enablePlayStoreRedirect(true);` in the `formLoadedSuccessfully` callback.

The Play Store application showed will be the one hosting the Usabilla SDK.   
This feature is disabled by default.

### Play Store redirect in V 3.+
In version 3.+ the SDK does not open the play store by itself anymore. If the user wants to be redirected there, the SDK will notify the hosting application with a broadcast called `"com.usabilla.redirectToPlayStore"`.
This broadcast will also be followed by `"com.usabilla.closeForm"`.