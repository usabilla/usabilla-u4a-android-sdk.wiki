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
- `setMiniFontSize(int miniFontSize)` sets the font size of small labels, such as those below a slider.


You can choose whether or not the titles will be displayed using a bold font setting `form.getThemeConfig().setTitlesInBold(false);`