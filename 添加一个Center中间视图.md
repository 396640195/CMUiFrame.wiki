```java

    @Override
    public CenterLayoutManager addCenterView(IContainerManager container) {
        CenterLayoutManager clt = CenterLayoutManager.buildGeneralLayout(container,R.layout.layout_center);
        return clt;
    }
//添加一个中间视图的遮罩层
    @Override
    public CenterMaskLayoutManager addCenterMaskView(IContainerManager container) {
        CenterMaskLayoutManager clt = CenterMaskLayoutManager.buildLayout(container,R.layout.layout_center_mask);
        //先隐藏这个层
        clt.getContentView().setVisibility(View.GONE);
        return clt;
    }
```


然后点击投资这一项, 让它弹出遮罩层
```java
 setElementViewVisible(ElementView.CenterMaskView,!isElementViewVisible(ElementView.CenterMaskView));

animateY(ElementView.CenterMaskView,Easing.EasingAnimation.EaseInOutQuart,1000);
                
```