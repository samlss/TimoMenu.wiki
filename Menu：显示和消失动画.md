在这个库中，当用TimoMenu.Builder构建菜单时，指定菜单显示和消失动画可以调用以下方法：
```java
setAnimation(Animation show, Animation dismiss)
```

如果你想菜单在显示或消失时不想要任何动画，可以调用以下方法：

```java
setUseDefaultAnimation(boolean use)
```



如果没指定显示动画和消失动画的话，将会根据你设置的菜单位置生成默认动画

如果菜单位于底部（显示时它会从底部上升，当它消失时会下降）

![bottom](https://github.com/samlss/TimoMenu/blob/master/screenshots/screenshot1.gif)



如果菜单位于中心（显示时它会逐渐变大，当它消失时会逐渐变小）

![center](https://github.com/samlss/TimoMenu/blob/master/screenshots/screenshot2.gif)



如果菜单位于顶部（它在显示时从顶部掉落，当它消失时上升）

![top](https://github.com/samlss/TimoMenu/blob/master/screenshots/screenshot3.gif)

