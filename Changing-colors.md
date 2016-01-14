##Color groups

All the elements of the feedback form have been divided in groups based on their role in the interface.
Changing a group color will affect all the elements of said group.

The groups and the element they affect are:

1. **Primary text color**: Changes the color of all the main text in the form, such as titles, user input and icon colors.
2. **Header color**: Changes the color of the action bar and the footer.
3. **Header text color**: Changes the color of the text displayed on the element with a Header color background.
4. **Accent color**: Changes the color of interactive or otherwise important components like sliders, checkboxes and buttons.
5. **Text on accent color**: Changes the color of the text displayed over elements with Accent color background, such as selected buttons.
6. **Hint color**: Changes the color of hint elements such as placeholders and text boxes.
7. **Error color:** Changes the color that highlights fields containing errors.
8. **Background color**: Changes the color of the background.

The following image displays an example of how the elements are grouped.

[[Images/wikiapp.jpg]]

## Changing the colors
All the colors can be changed using the appropriate methods made available by [[UBFormClient]].

There are two way of setting a color:

**With a color from the android resources using:**
* setHeaderColorRes
* setHeaderTextColorRes
* setErrorColorRes
* setPrimaryTextColorRes
* setHintColorRes
* setAccentColorRes
* setTextOnAccentColorRes
* setBackgroundColorRes

**Or directly using a color int using:**
* setHeaderColor
* setHeaderTextColor
* setErrorColor
* setPrimaryTextColor
* setHintColor
* setAccentColor
* setTextOnAccentColor
* setBackgroundColor

Make sure to always use the correct method based on your input parameter, otherwise the form will crash.
A warning will be displayed if you accidentally use the wrong method.


You can chain configuration method and configure your form during the initialization as follows
```
UBFormClient client = new UBFormClient(this)
                   .setPrimaryTextColor(Color.parseColor("#FFFFFF"))
                   .setHintColor(Color.parseColor("#FFFFFF"))
                   .setHeaderColor(Color.parseColor("#FF0000"))
                   .setAccentColorRes(R.color.accent)
                   .setBackgroundColorRes(R.color.background_color);
```