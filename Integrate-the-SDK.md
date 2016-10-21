## Gradle instruction

The Usabilla SDK are currently served through JCenter.
In your gradle files,

* Make sure `jcenter()` is included in your repositories.
* Add compile `com.usabilla.sdk:ubform:3.0` to the dependencies of your gradle build script.

## In the code

* Import the SDK in your activity using `import com.usabilla.sdk.ubform.UBFormClient;`
* Implement the `UBFormInterface` in your activity or fragment
* Call `openFeedbackForm` passing your Form ID to show the form you created in the web interface.
* The SDK will return an instance of `Form`, which is a subclass of `android.support.v4.app.Fragment`

 
This is an example of how your activity should look like:

```
public class MainActivity implements UBFormInterface {

    private UBFormClient client;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        UBFormClient.initClient(getApplicationContext());

             UBFormClient.loadFeedbackForm("57adda5864ad10cab9875b91", getApplicationContext(), MainActivity.this);

    }

  @Override
    public void formLoadedSuccessfully(Form form, boolean b) {
       //your code
    }

    @Override
    public void formFailedLoading(Form form) {
      //your code
    }


    @Override
    public void textForMainButtonUpdated(String s) {

    }
}
```

### Screenshot
You can decide wether or not to attach a screenshot in your form.
In order to attach a screenshot to the feedback item you can either:
* Let our SDK generate a screenshot of the currently displayed screen you by calling `client.takeScreenshot()`
* Take a screenshot of a particular view using `UBFormClient.takeScreenshot(view)`
* Specify a custom image to be used as screenshot using `UBFormClient.setCustomScreenshot(bitmap);`

By default, the user can remove any screenshot attached to the feedback form.  
You can force the user to submit a screenshot in his feedback form by calling `UBFormClient.setIsScreenshotForced(true);`.   

## Communication with the App 
The SDK communicates with the main app trough a broadcasts.
Specifically, the SDK will send out these broadcasts:
- `"com.usabilla.closeForm"` when the user wants the form to be closed or to disappear
- `"com.usabilla.redirectToPlayStore"` when the user wants to open the Play Store on the app's page

## External Navigation
It is possible to hide the default navigation and cancel button in the SDK and provide your own (ex. in the action bar).

 To do so you must:
- set `form.hideDefaultNavigationButton(true);`  and `form.hideCancelButton(true);`
- call `form.getTextForMainButton()` to get the text for your navigation button.
- when the user presses your navigation button, call `form.navigationButtonPushed()`. This method will also return the text for the navigation button (it could change from "Next" to "Submit")


## ProGuard 
If you are using Proguard, add the following line to your configuration
```
    -keep class com.usabilla.sdk.ubform.data.** { *; }
```