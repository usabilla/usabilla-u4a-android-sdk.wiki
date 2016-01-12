##Colour groups

All the elements of the feedback from have been divided in groups based on their role in the interface.
Changing a group colour will affect all the elements of said group.

The groups are and the element they affect are:

1. **Primary text colour**: Changes the colour of all the main text in the form, such as titles, user input and icon colours.
2. **Header colour**: Changes the colour of the action bar and the footer.
3. **Header text colour**: Changes the colour of the text displayed on the element with a Header colour background.
4. **Accent colour**: Changes the color of interactive or otherwise important components like sliders, checkboxes and buttons.
5. **Text on accent colour**: Changes the colour of the text displayed over elements with Accent colour background, such as selected buttons.
6. **Hint colour**: Changes the colour of hint elements such as placeholders and text boxes.
7. **Background colour**: Changes the colour of the background.

The following image displays an example of how the elements are grouped.


## Changing the colours
All the colours can be changed using the appropriate methods made available by [[UBFormClient]].

There are two way of setting a color:

**With a colour from the android resources using:**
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


You can chain configuration method and configure your form during the initialisation as follow
```
UBFormClient client = new UBFormClient(this)
                   .setPrimaryTextColor(Color.parseColor("#FFFFFF"))
                   .setHintColor(Color.parseColor("#FFFFFF"))
                   .setHeaderColor(Color.parseColor("#FF0000"))
                   .setAccentColorRes(R.color.accent)
                   .setBackgroundColorRes(R.color.background_color);
```