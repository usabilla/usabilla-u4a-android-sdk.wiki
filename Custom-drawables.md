## Custom Emoticons
It is possible to use custom drawables instead of the one provided natively in the SDK.
You can either:
* Provide five images that will be used instead of the Usabilla's default emoticons. The images will be displayed with an alpha value of 0.5 when unselected, and with an alpha value of 1 when selected.
* Provide ten images, divided in two list of five. Five for the selected and five for the unselected version of the icon.

You must provide the drawables in an ordinated list as such:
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
            //To set only one version of the emoticons
            client.setCustomEmoticons(selected);
            //To set both version of the emoticons
            client.setCustomEmoticons(selected, unselected);
     } catch (ThemeConfig.InvalidEmoticons invalidEmoticons) {
            invalidEmoticons.printStackTrace();
     }
```
The element 0 will be the lowest or leftmost item, while the 5th element will be the highest or rightmost.