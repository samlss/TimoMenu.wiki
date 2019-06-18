### ItemView

![item](https://github.com/samlss/TimoMenu/blob/master/screenshots/item_picture.png)

这里我只支持上面图片的显示样式，图片+文本，即ImageView + TextView

### Builder

需要使用Builder来构建对象，以下是使用示例：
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



#### 关于itemWidth:

如果你没有指定itemWidth的话，会使用默认的值.

如果你希望菜单刚好能够显示多少个item的时候，可参考下面例子：

```java
//菜单定义如下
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



如果菜单的宽为屏幕宽度(screen width ), 并且希望一页显示5个item

那么itemWidth值为 :

```java
int itemWidth = screenWidth - menuMarginLeft - menuMarginRight - menuPaddingLeft - menuPaddingRight;
```

根据以上菜单的定义，itemWidht值为:

```java
int itemWidth = screenWidth - 20 - 20 - 10 - 10;
```



以下为TimoItemViewParameter.Builder的所有方法:

| Method                                                       | Description                     |
| ------------------------------------------------------------ | ------------------------------- |
| setWidth(int width)                                          | 设置item的宽度                  |
| setHeight(int height)                                        | 设置item的高度                  |
| setUseDefaultBackgroundDrawable(boolean useDefaultBackgroundDrawable) | 设置Item是否使用默认的背景      |
| setBackgroundDrawable(Drawable backgroundDrawable)           | 设置item的背景                  |
| setBackgroundDrawableRes(int backgroundDrawableRes)          | 设置item的背景                  |
| setImageWidth(int imageWidth)                                | 设置ImageView的宽度             |
| setImageHeight(int imageHeight)                              | 设置ImageView的高度             |
| setImageMargin(Rect imageMargin)                             | 设置ImageView的margin值         |
| setImagePadding(Rect imagePadding)                           | 设置ImageView的padding值        |
| setNormalImageRes(int normalImageRes)                        | 设置正常状态的ImageView的图片id |
| setNormalImageDrawable(Drawable normalImageDrawable)         | 设置高亮状态的ImageView的图片   |
| setHighlightedImageRes(int highlightedImageRes)              | 设置高亮状态的ImageView的图片id |
| setHighlightedImageDrawable(Drawable highlightedImageDrawable) | 设置高亮状态的ImageView的图片   |
| setScaleType(ImageView.ScaleType scaleType)                  | 设置ImageView的ScaleType        |
| setTextWidth(int textWidth)                                  | 设置TextView的宽度              |
| setTextHeight(int textHeight)                                | 设置TextView的高度              |
| setTextMargin(Rect textMargin)                               | 设置TextView的margin值          |
| setTextPadding(Rect textPadding)                             | 设置TextView的padding值         |
| setNormalText(String normalText)                             | 设置正常状态下显示的文本        |
| setNormalTextRes(int normalTextRes)                          | 设置正常状态下显示的文本id      |
| setHighlightedText(String highlightedText)                   | 设置高亮状态下显示的文本        |
| setHighlightedTextRes(int highlightedTextRes)                | 设置高亮状态下显示的文本id      |
| setTextSize(float textSize)                                  | 设置文本字体大小                |
| setNormalTextColor(int normalTextColor)                      | 设置正常状态的文本颜色          |
| setNormalTextColorRes(int normalTextColorRes)                | 设置正常状态的文本颜色id        |
| setHighlightedTextColor(int highlightedTextColor)            | 设置高亮状态的文本颜色          |
| setHighlightedTextColorRes(int highlightedTextColorRes)      | 设置高亮状态的文本颜色id        |
| setEllipsize(TextUtils.TruncateAt ellipsize)                 | 设置TextView的ellipsize         |



关于item的出场动画: 可以看 [这里](https://github.com/samlss/TimoMenu/wiki/Item:-%E5%87%BA%E5%9C%BA%E5%8A%A8%E7%94%BB)