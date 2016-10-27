**Custom localization is available from version 2.1.5**    
For all the text that is not customizable in the web interface, you can provide your own translation using a string resource file inside your application.

### String file contents
If you want to provide your own translation, you need to override the strings in the default usabilla SDK.
You can do so by providing a string with the same name in your main application string resource file.   This will override the SDK default value and yours will be displayed instead.


The default string resource file is the following:
```
//Default usabilla english localisation
<string name="usa_dialog_saving">Saving data</string>
<string name="usa_fix_errors">Please fix the errors in red</string>
<string name="usa_screenshot_title">Screenshot (optional)</string>
<string name="usa_gallery_title">Select a Picture</string>
<string name="usa_loading_dialog">Loading</string>
<string name="usa_thank_you_dialog_more_feedback">Give more feedback</string>
<string name="usa_thank_you_dialog_done">Done</string>
<string name="usa_thank_you_text_default">Thank you for sharing your feedback with us.</string>
<string name="usa_thank_you_title_default">Thanks!</string>
<string name="usa_submit_text">Submit</string>
<string name="usa_rate_on_play_store">Rate on the play store</string>
<string name="usa_close_form">Close</string>

```