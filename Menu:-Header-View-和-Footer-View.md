![图片](https://github.com/samlss/TimoMenu/blob/master/screenshots/header_footer_sample.png)

上图可以看到，上面部分红色框为头部，下面部分红色框为尾部

可参考demo中的 'Header & Footer'


### 头部

有两个方法可以将头部添加到menu里面去，可通过TimoMenu 或者 TimoMenu.Builder调用:

| 方法                                  | 描述                           |
| --------------------------------------- | ------------------------------------- |
| setHeaderView(View headerView)          | 指定一个头部view     |
| setHeaderLayoutRes(int headerLayoutRes) | 指定一个头部布局id |



### 尾部
有两个方法可以将尾部添加到menu里面去，可通过TimoMenu 或者 TimoMenu.Builder调用:

| Method                                  | Description        |
| --------------------------------------- | ------------------ |
| setFooterView(View headerView)          | 指定一个尾部view   |
| setFooterLayoutRes(int headerLayoutRes) | 指定一个尾部布局id |



### 关于 'setHeaderView' 和'setFooterView'的LayoutParams

如果直接指定一个没有LayoutParams的视图，则可能导致头部视图和尾部视图宽度和高度属性无效。

当你需要调用setHeaderView(View headerView)或者setFooterView(View headerView)传递一个view的时候，在创建view的时候，最好像下面这样定义：

```java
 View footer = getLayoutInflater().inflate(R.layout.layout_footer, mTimoMenu.getMenuView(), false);
```

