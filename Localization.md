**Custom localization is available from version 2.1.5**    
For all the text that is not customizable in the web interface, you can provide your own translation using a string resource file inside your application.

### String file contents
If you want to provide your own translation, you need to override the strings in the default usabilla SDK.
You can do so by providing a string with the same name in your main application string resource file.   This will override the SDK default value and yours will be displayed instead.


The default string resource file is the following:
```
//Default usabilla english localisation
    <!-- Error that appears under the title -->
    <string name="usa_field_error">Please check this field</string>
    <!-- General error (overridden by web configuration) -->
    <string name="usa_fix_errors">Please fix the errors</string>
    <!-- Title for the screenshot component -->
    <string name="usa_screenshot_title">Screenshot (optional)</string>
    <!-- Add screenshot text -->
    <string name="usa_screenshot_message">Add screenshot</string>
    <string name="usa_gallery_title">Select a Picture</string>
    <string name="usa_thank_you_dialog_more_feedback">Give more feedback</string>
    <string name="usa_rate_on_play_store">Rate on the play store</string>
    <string name="usa_toolbar_continue">Continue</string>
    <string name="usa_close_form">Close</string>
    <string name="usa_submit_text">Submit</string>

```