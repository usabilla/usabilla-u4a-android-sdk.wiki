##Color groups

All the elements of the feedback form have been divided in groups based on their role in the interface.
Changing a group color will affect all the elements of said group.

The groups and the element they affect are:

1. **Title color**: Changes the color of all the question titles.
2. **Accent color**: Changes the color of interactive or otherwise important components like sliders, checkboxes and buttons.
3. **Text color**: Changes the color of the general text, such as user input, paragraphs, checkboxes etc.
4. **Error color:** Changes the color that highlights fields containing errors.
5. **Background color**: Changes the color of the background.
6. **Text on accent color**: Changes the color of the text displayed over elements with Accent color background, such as selected buttons.


The following image displays an example of how the elements are grouped.

[[Images/colors_apps_wiki_android1@2x.png]]
[[Images/colors_apps_wiki_android2@2x.png]]

## Changing the colors
All the colors can be changed in the Usabilla web interface, during the editing of any form.
**Color customisation from the web interface is available only from v3.0**


Colors can also be changed in the SDK, although they will permanently override those set in the web interface.

Colors can be changed by editing the ThemeConfig object of the form during the `formLoadedSucesfully` callback
obtained with `ThemeConfig themeConfig = form.getThemeConfig();`


```
@Override
public void formLoadedSuccessfully(Form form, boolean active) {
        ThemeConfig themeConfig = form.getThemeConfig();
        form.getThemeConfig().setFont("MiloOT.otf", getApplicationContext());
        form.getThemeConfig().setBackgroundColor(getResources().getColor(R.color.background));
        form.getThemeConfig().setCustomRatingBarDrawable(R.drawable.ic_catoff45dp,R.drawable.ic_caton45dp, getApplicationContext());
}
```

The setters are
* setErrorColor
* setTextColor
* setTitleColor
* setAccentColor
* setTextOnAccentColor
* setBackgroundColor

and the parameter must be a color int.


All customisation methods must be called before the form view is displayed. Those called after will take place only when the form UI is refreshed (ex. closing and reopening the form).

