### ItemView

![item](https://github.com/samlss/TimoMenu/blob/master/screenshots/item_picture.png)

Here I only support one of the above display style, picture + text, an item view has an ImageView and a TextView.

### Builder

You need to use the Builder to build a object of item, The following is an example of use:
```java
TimoItemViewParameter parameter = new TimoItemViewParameter.Builder()
                .setWidth(itemWidth)
                .setImagePadding(new Rect(10, 10, 10, 10))
                .setTextPadding(new Rect(5, 0, 5, 0))
                .setNormalImageRes(normalImageRes)
                .setHighlightedImageRes(highlightImageRes)
                .setNormalTextRes(normalTextRes)
                .setNormalTextColorRes(normalTextColorRes)
                .setHighlightedTextColorRes(highlightTextColorRes)
                .build();
```



#### About itemWidth:

If you don't specify itemWidth, the default width will be used.

If you want the menu page to display just a few items, then you can refer to the following practices.

```java
//The menu is defined as follows
TimoMenu timoMenu = new TimoMenu.Builder()
        .setGravity(Gravity.BOTTOM)
        .setMenuBackgroundDrawable(new ColorDrawable(Color.RED))
        .setMenuMargin(new Rect(20, 20, 20, 20))
        .setMenuPadding(new Rect(10, 10, 10,10))
        .setDimColor(Color.GRAY)
        .setMoveToTheFirstOneWhenShow(true)
        .addRow('ItemAnimation', ' List<TimoItemViewParameter>')
        .build();
```



If the width of menu is screen width, and i want one page can just show 5 items.

So the itemWidth is :

```java
int itemWidth = screenWidth - menuMarginLeft - menuMarginRight - menuPaddingLeft - menuPaddingRight;
```

Follow the menu definition above, the itemWidth is:

```java
int itemWidth = screenWidth - 20 - 20 - 10 - 10;
```



The following are all the methods of the TimoItemViewParameter.Builder:

| Method                                                       | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| setWidth(int width)                                          | Set width for this item view.                                |
| setHeight(int height)                                        | Set width for this item view.                                |
| setUseDefaultBackgroundDrawable(boolean useDefaultBackgroundDrawable) | Whether to use the default background drawable, the default is true. |
| setBackgroundDrawable(Drawable backgroundDrawable)           | Set the background drawable for the item view.               |
| setBackgroundDrawableRes(int backgroundDrawableRes)          | Set the background drawable resource for the item view.      |
| setImageWidth(int imageWidth)                                | Set the width of the ImageView.                              |
| setImageHeight(int imageHeight)                              | Set the width of ImageView.                                  |
| setImageMargin(Rect imageMargin)                             | Set the margins of the ImageView                             |
| setImagePadding(Rect imagePadding)                           | Set the padding of the ImageView                             |
| setNormalImageRes(int normalImageRes)                        | Set the image resource when the button is at normal-state.   |
| setNormalImageDrawable(Drawable normalImageDrawable)         | Set the image drawable when the button is at normal-state.   |
| setHighlightedImageRes(int highlightedImageRes)              | Set the image resource when the button is at highlighted-state |
| setHighlightedImageDrawable(Drawable highlightedImageDrawable) | Set the image drawable when the button is at highlighted-state. |
| setScaleType(ImageView.ScaleType scaleType)                  | Set the scale type of the ImageView.                         |
| setTextWidth(int textWidth)                                  | Set the width of TextView.                                   |
| setTextHeight(int textHeight)                                | Set the height of TextView.                                  |
| setTextMargin(Rect textMargin)                               | Set the margins of TextView.                                 |
| setTextPadding(Rect textPadding)                             | Set the padding of TextView.                                 |
| setNormalText(String normalText)                             | Set the text string when the button is at normal-state.      |
| setNormalTextRes(int normalTextRes)                          | Set the text resource when the button is at normal-state.    |
| setHighlightedText(String highlightedText)                   | Set the text string when the button is at highlighted-state. |
| setHighlightedTextRes(int highlightedTextRes)                | Set the text resource when the button is at highlighted-state. |
| setTextSize(float textSize)                                  | Set the text size of the TextView.                           |
| setNormalTextColor(int normalTextColor)                      | Set the normal color oft the TextView.                       |
| setNormalTextColorRes(int normalTextColorRes)                | Set the normal color resource of the TextView.               |
| setHighlightedTextColor(int highlightedTextColor)            | Set the highlighted color of the TextView.                   |
| setHighlightedTextColorRes(int highlightedTextColorRes)      | Set the highlighted color resource of the TextView.          |
| setEllipsize(TextUtils.TruncateAt ellipsize)                 | Set the ellipsize of the  TextView.                          |



About the item animation: you can read [here](https://github.com/samlss/TimoMenu/wiki/Item:-Animation)