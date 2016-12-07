It is possible to change the font of the feedback form using the method `setFont` on the desired form ThemeConfig  object.


```
@Override
public void formLoadedSuccessfully(Form form, boolean active) {
    Typeface customFont = Typeface.createFromAsset(getAssets(),"fonts/font.otf");
    form.getThemeConfig().setFont(customFont, getApplicationContext());
}
```

It is also possible to customise the font size calling the following methods on the form's ThemeConfig object:

- `setTitleFontSize(int titleFontSize)` sets the font size of the questions titles.
- `setTextFontSize(int textFontSize)` sets the general font size of the form (user input, paragraphs, placeholder, checkboxes ecc.).
- `setMiniTextSize(int miniTextSize)` sets the font size of small labels, such as those below a slider.