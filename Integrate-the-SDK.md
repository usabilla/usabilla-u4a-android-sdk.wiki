## Gradle instruction

The Usabilla SDK are currently served through JCenter.
In your gradle files,

* Make sure `jcenter()` is included in your repositories.
* Add compile `com.usabilla.sdk:ubform:2.1.+` to the dependencies of your gradle build script.

## In the code

* Import the SDK in your activity using `import com.usabilla.sdk.ubform.UBFormClient;`
* Initialise the UbFormClient in the `onCreate()` method of your activity.
* Call `openFeedbackForm` passing your App ID to show the form you created in the web interface.
* Use `setShakeFeedbackForm` to automatically open the form if the device is shaken.
* Remember to call `onResume` and `onPause` on the UbFormClient according to the state of your activity.

This is an example of how your activity should look like:

```
public class MainActivity{

    private UBFormClient client;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        client = new UBFormClient(this);
       
        this.findViewById(R.id.feedbackButton).setOnClickListener(new Button.OnClickListener() {
            public void onClick(View v) {
                client.takeScreenshot();
                client.openFeedbackForm("AppID");
            }
        });
    }

    @Override
    protected void onResume() {
        super.onResume();
        client.onResume();
    }

    @Override
    protected void onPause() {
        super.onPause();
        client.onPause();
    }
}
```

### Screenshot
You can decide wether or not to attach a screenshot in your form.
In order to attach a screenshot to the feedback item you can either:
* Let our SDK generate a screenshot of the currently displayed screen you by calling `client.takeScreenshot()`
* Take a screenshot of a particular view using `client.takeScreenshot(view)`
* Specify a custom image to be used as screenshot using `client.setCustomScreenshot(bitmap);`

By default, the user can remove any screenshot attached to the feedback form.  
You can force the user to submit a screenshot in his feedback form by calling `client.forceScreenshotSubmission(true);`.   


### Shake Listener
You can set the form to automatically open when the user shakes his device using

`client.setShakeFeedbackForm("AppID");`

if you would also like the SDK to take a screenshot when the user shakes the device, you can use   

`client.setShakeFeedbackForm("AppID", true);`


## ProGuard 
If you are using Proguard, add the following line to your configuration
```
    -keep class com.usabilla.sdk.ubform.data.** { *; }
```