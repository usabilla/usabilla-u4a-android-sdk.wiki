You can set a number of custom variables that will be reported alongside the other feedback data in the Usabilla web interface.

Custom variables are held in a JSON object and, as long as the JSON object is valid, will be reported correctly.

**Note that dot notation in the variable key is not supported and will prevent the feedback item from being correctly received in our servers.**



To make sure the variables are properly displayed in the web interface it is advised to keep the JSON object fairly simple and to not nest more than one object into another.

```
    JSONObject customVars = new JSONObject();
    try {
        customVars.put("user", "mario");
        customVars.put("uid", 12345);
    } catch (JSONException e) {
    }
```

Once you have created your JSON containing all the variables you want, pass it as a parameter when opening the feedback form. You must pass the JSON object everytime you wish to track its content.

`    openFeedbackForm(AppID, customVars);
`

