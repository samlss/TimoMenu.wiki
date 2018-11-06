当使用

```java
TimoMenu.addRow(ItemAnimation itemAnimation, List<TimoItemViewParameter> timoItemViewParameters)
```

或者 

```java
TimoMenu.Builder.addRow(ItemAnimation itemAnimation, List<TimoItemViewParameter> timoItemViewParameters)
```



的时候，需要传递一个itemAnimation的参数，这里定义了一个基类，让你可以自定义item的出场动画

```java
public abstract class ItemAnimation {
    /**
     * Get the animation when the menu is showing.
     *
     * @param itemView The item view.
     * @param positionOfVisibleViews The position in all visible views of the row.
     * @return The animation that executed when the item view is displayed.
     * */
    public abstract Animation getAnimation(TimoItemView itemView, int positionOfVisibleViews);

    /**
     *  Get the animator when the menu is showing.
     *
     * @param itemView The item view.
     * @param positionOfVisibleViews The position in all visible views of the row.
     * @return The animation that executed when the item view is displayed.
     * */
    public abstract Animator getAnimator(TimoItemView itemView, int positionOfVisibleViews);
}
```



在这个基类中，你可以定义使用Animation或者Animator

我这这里定义了8种动画，其中参考了 [daimajia/AndroidViewAnimations](https://github.com/daimajia/AndroidViewAnimations).

1. FlipItemAnimation
2. ScaleItemAnimation
3. BombItemAnimation
4. StandUpItemAnimation
5. BounceItemAnimation
6. BounceInDownItemAnimation
7. BounceInUpItemAnimation
8. RotateItemAnimation

以下为8种动画的显示动图:

![item animations](https://github.com/samlss/TimoMenu/blob/master/screenshots/screenshot4.gif)



### 注意

关于参数**'positionOfVisibleViews'**, 我们看一下下面的图片

![position](https://github.com/samlss/TimoMenu/blob/master/screenshots/position_of_visible_views.png)



在菜单中, 一行有6个item, 但是只有4个可见,  item2, item3, item4, item5.

所以positionOfVisibleViews代表:

- item2 : position = 0
- item3 : position = 1
- item4 : position = 2
- item5 : position = 3



