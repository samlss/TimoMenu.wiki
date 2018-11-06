该库有三个监听器用于监听菜单事件



[TimoMenuListener](https://github.com/samlss/TimoMenu/blob/master/timomenu/src/main/java/me/samlss/timomenu/interfaces/TimoMenuListener.java)

```java
timoBuilder.setTimoMenuListener(new TimoMenuListener() {
    @Override
    public void onShow() {
    //当菜单完全显示的时候，会调用此接口
    }

    @Override
    public void onDismiss() {
    //当菜单完全消失的时候，会调用此接口
    }
    })
```



[OnTimoItemClickListener](https://github.com/samlss/TimoMenu/blob/master/timomenu/src/main/java/me/samlss/timomenu/interfaces/OnTimoItemClickListener.java)

```java
timoBuilder.setTimoItemClickListener(new OnTimoItemClickListener() {
    @Override
    public void onItemClick(int row, int index, TimoItemView view) {
        //当item点击的时候会调用此接口
        //row: 菜单的哪一行，从0开始
        //index: 哪一行的下标，从0开始
        //view: 点击的item view
    }
})
```


[OnTimoItemTouchListener](https://github.com/samlss/TimoMenu/blob/master/timomenu/src/main/java/me/samlss/timomenu/interfaces/OnTimoItemTouchListener.java)
```java
 timoBuilder.setTimoItemTouchListener(new OnTimoItemTouchListener() {
     @Override
     public boolean onItemTouch(int row, int index, MotionEvent event, TimoItemView view) {
         //当item触摸的时候会调用此接口
         //row: 菜单的哪一行，从0开始
         //index: 哪一行的下标，从0开始
         //view: 点击的item view

        //这里可以定制你的点击动画
        return false;
    }
    })
```

