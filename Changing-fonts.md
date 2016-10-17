It is possible to change the font of the feedback form using the method `setFont` on the desired form ThemeConfig  object.


```
@Override
public void formLoadedSuccessfully(Form form, boolean active) {
    Typeface customFont = Typeface.createFromAsset(getAssets(),"fonts/font.otf");
    form.getThemeConfig().setFont(customFont, getApplicationContext());
}
```