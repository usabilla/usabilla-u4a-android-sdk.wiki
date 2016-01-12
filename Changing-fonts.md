It is possible to change the font of the feedback form using the method `setFont` made available in [[UBFormClient]].


```
Typeface customFont = Typeface.createFromAsset(getAssets(),"fonts/font.otf");
UBFormClient client = new UBFormClient(this).setFont(customFont);
```