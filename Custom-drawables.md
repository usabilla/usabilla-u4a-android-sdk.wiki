In the web interface you can choose wether to show five emoticons or a more classical star rating to the user. Here are the instructions on how to customize both the emoticons and the stars.

**We recommend using square images, 60 dp high, with transparent background.  
For best results, leave a few transparent pixels around the actual icon.  
Do not use xml generated drawables, use only reference to .png drawables resources.   
Always remember to provide different version of the image for different screen densities**

## Custom Emoticons
It is possible to use custom drawables instead of the one provided natively in the SDK.  
These custom drawables must be set before the feedback is displayed to the user.

To do so, you must provide a list (or two, depending on what you want to achieve) of five drawables that will be used instead of the Usabilla's default emoticons.
The element 0 will be the lowest or leftmost item, while the 5th element will be the highest or rightmost.
The SDK will raise an exception if one or more element are invalid.

### Provide only the selected version
You can provide only one list containing the selected version of the icons.

The images will be displayed with an alpha value of 0.5 when unselected, and with an alpha value of 1 when selected.


```
     List<Drawable> selected = new ArrayList<>();
     for (int i=0; i < 5; i++) {
       selected.add(getResources().getDrawable(R.drawable.enabledSmile));
     }

     try {
            //To set only one version of the emoticons
            client.setCustomEmoticons(selected, null);
     } catch (ThemeConfig.InvalidEmoticons invalidEmoticons) {
            invalidEmoticons.printStackTrace();
     }
```

### Provide both the selected and unselected version
You can provide two lists containing the selected and the unselected version of the icons.

The icons drawable will be selected from one of the two lists according to its state.
```
     List<Drawable> selected = new ArrayList<>();
     for (int i=0; i < 5; i++) {
       selected.add(getResources().getDrawable(R.drawable.enabledSmile));
     }

     List<Drawable> unselected = new ArrayList<>();
     for (int i=0; i < 5; i++) {
       unselected.add(getResources().getDrawable(R.drawable.disabledSmile));
     }

     try {
            //To set both version of the emoticons
            client.setCustomEmoticons(selected, unselected);
     } catch (ThemeConfig.InvalidEmoticons invalidEmoticons) {
            invalidEmoticons.printStackTrace();
     }
```

### Remove previously set drawables
To restore the drawables to the default ones, simply call 
```
try {
            //To set both version of the emoticons
            client.setCustomEmoticons(null, null);
     } catch (ThemeConfig.InvalidEmoticons invalidEmoticons) {
            invalidEmoticons.printStackTrace();
     }
```
Passing null as parameteres.


##Custom star in Rating Bar
**Customisation of the rating bar is only available on Android version 21 or later**


You can change the appearance of the star in the Android Rating Bar by calling `setCustomRatingBarDrawable` and passing two drawable resources.
The first will be the background of the unselected star, the second the actual star:
```
   UBFormClient client = new UBFormClient(this)
                    .setCustomRatingBarDrawable(R.drawable.ic_starOff, R.drawable.ic_starOn);
```

Keep in mind that, in order to see a Rating Bar in your form, you must first enable it in the [Usabilla for App](https://app.usabilla.com/member/apps/) page.