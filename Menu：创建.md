## Builder
需要使用Builder来构建菜单对象，以下是一个使用示例：
```java
TimoMenu timoMenu = new TimoMenu.Builder()
        .setGravity(Gravity.BOTTOM)
        .setMenuBackgroundDrawable(new ColorDrawable(Color.RED))
        .setMenuMargin(new Rect(10, 10, 10, 10))
        .setMenuPadding(new Rect(10, 10, 10,10))
        .setDimColor(Color.GRAY)
        .setMoveToTheFirstOneWhenShow(true)
        .addRow('ItemAnimation', ' List<TimoItemViewParameter>')
        .build();

timoMenu.show();//显示时带有动画

timoMenu.showImmediately(); //马上显示，没有动画

timoMenu.dismiss(); //消失时带有动画

timoMenu.dismissImmediately(); //马上消失，没有动画
```



Builder的构造函数:

| 构造函数                           | 描述                                                         |
| ---------------------------------- | :----------------------------------------------------------- |
| public Builder(Activity activity)  | 菜单会显示在activity上, 将添加到activity.getWindow().getDecorView()上 |
| public Builder(ViewGroup rootView) | 菜单会显示在这个ViewGroup上                                  |



以下为 [TimoMenu.Builder](https://github.com/samlss/TimoMenu/blob/master/timomenu/src/main/java/me/samlss/timomenu/TimoMenu.java)的所有方法:

| 方法                                                         | 描述                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| setGravity(int gravity)                                      | 设置菜单的位置，默认为底部                                   |
| setMenuMargin(Rect menuMarginRect)                           | 设置菜单的margin值                                           |
| setMenuPadding(Rect menuPaddingRect)                         | 设置菜单的padding值                                          |
| setDimColor(int color)                                       | 设置暗淡颜色                                                 |
| setMenuBackgroundDrawable(Drawable menuBackgroundDrawable)   | 设置菜单背景drawable                                         |
| setMenuBackgroundRes(int menuBackgroundRes)                  | 设置菜单背景drawable id                                      |
| setMoveToTheFirstOneWhenShow(boolean moveToTheFirstOneWhenShow) | 设置菜单显示的时候，是否将每一行移动到第一个位置，默认为true |
| setDividerLine(TimoDividerLine dividerLine)                  | 设置菜单每一行之间的分割线                                   |
| setUseDefaultDividerLine(boolean use)                        | 设置菜单是否采用默认的分割线，默认为true                     |
| setAnimation(Animation show, Animation dismiss)              | 设置菜单的显示和消失动画                                     |
| setUseDefaultAnimation(boolean use)                          | 当没有调用上面接口指定动画的时候，是否使用默认动画，默认为true |
| setHeaderView(View headerView)                               | 设置菜单头部                                                 |
| setHeaderLayoutRes(int headerLayoutRes)                      | 设置菜单头部                                                 |
| setFooterView(View footerView)                               | 设置菜单尾部                                                 |
| setFooterLayoutRes(int footerLayoutRes)                      | 设置菜单尾部                                                 |
| setTimoMenuListener(TimoMenuListener timoMenuListener)       | 设置菜单监听器，显示或消失的时候会回调此接口                 |
| setTimoItemTouchListener(OnTimoItemTouchListener itemTouchListener) | 设置菜单item的触摸监听                                       |
| setTimoItemClickListener(OnTimoItemClickListener timoItemClickListener) | 设置菜单item的点击监听                                       |
| addRow(ItemAnimation itemAnimation, List<TimoItemViewParameter> timoItemViewParameters) | 添加一行item                                                 |
| build()                                                      | 构建菜单                                                     |



以下为 [TimoMenu](https://github.com/samlss/TimoMenu/blob/master/timomenu/src/main/java/me/samlss/timomenu/TimoMenu.java)的所有方法:

| 方法                                                         | 描述                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| show()                                                       | 显示时带有动画                                               |
| showImmediately()                                            | 马上显示，没有动画                                           |
| dismiss()                                                    | 消失时带有动画                                               |
| dismissImmediately()                                         | 马上消失，没有动画                                           |
| setItemAnimation(int row, ItemAnimation itemAnimation)       | 给每一行设置item的出场动画                                   |
| setMoveToTheFirstOneWhenShow(boolean moveToTheFirstOneWhenShow) | 设置菜单显示的时候，是否将每一行移动到第一个位置，默认为true |
| boolean isShowing()                                          | 判断菜单是否正在显示                                         |
| MenuView getMenuView()                                       | 获取菜单的view                                               |
| List<List<TimoItemView>> getRows()                           | 获取所有行的所有item                                         |
| List<HorizontalScrollView> getScrollViews()                  | 获取所有行的HorizontalScrollView                             |
| setHeaderView(View headerView)                               | 设置菜单头部                                                 |
| setHeaderLayoutRes(int headerLayoutRes)                      | 设置菜单头部                                                 |
| setFooterView(View footerView)                               | 设置菜单尾部                                                 |
| setFooterLayoutRes(int footerLayoutRes)                      | 设置菜单尾部                                                 |
| addRow(ItemAnimation itemAnimation, List<TimoItemViewParameter> timoItemViewParameters) | 添加一行item                                                 |



### 注意

考虑到菜单并不需要显示太多的item，因此这里使用了HorizontalScrollView来装载item



怎样构建item: 可以看[这里](https://github.com/samlss/TimoMenu/wiki/Item:-%E5%88%9B%E5%BB%BA)

关于头部和尾部: 可以看[这里](https://github.com/samlss/TimoMenu/wiki/Menu:-Header-View-%E5%92%8C-Footer-View)

关于监听器: 可以看[这里](https://github.com/samlss/TimoMenu/wiki/Menu%EF%BC%9A%E7%9B%91%E5%90%AC%E5%99%A8)