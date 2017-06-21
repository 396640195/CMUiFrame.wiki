[TOC]
### 一.CMXnUIFrame介绍
  **CMXnUIFrame** 为Common  XiaoNiu UI Frame 的简称(**下文简称为UIFrame**),  针对安卓应用UI开发的共性进行了封装, 界面的主要组成部分有:Header,Top,Center,Bottom,Dialog,ErrorShow, 一个完整的移动端app的界面基本全都是由这些部分组成,  所有元素当然是可选. 那么CMXnUiFrame针对这些界面元素进行了抽象封装,主要有这么一些层级管理器:
  - **头部布局管理** HeaderLayoutManager
  - **顶部布局管理** TopLayoutManager
  - **中间内容布局管理** CenterLayoutManager
  - **中间覆盖层布局管理** CenterMaskLayoutManager
  - **全屏布局管理** FullScreenLayoutManager



**在此框架之下开发UI, 有如下几个优点:**
- 1.可以大大提升界面开发效率,很多重复工作可以写一次整个项目复用
- 2.在开发之初就已经为你做了最大布局层级优化,提升了应用效率;
- 3.抽象了应用层常用的场景, 可以动态定制界面元素;
- 4.你只需给定一个你关心的最小单元的layout布局文件即可, 且不影响布局层级; 
      layout可以是一个View,不一定是容器;


###二.UI开发之基类
  UIFrame提供了两个基类,你可根据实际需求继承基中一个即可. 
  - **1. UIFrameBasicActivity**
  - **2. UIFrameBasicFragment**
```java
public abstract class UIFrameBasicActivity extends FragmentActivity implements
        IBasicViewAdapter,
        IViewCommonBehavior,
        OnRefreshListener 
{

}
```
  这两个基类都实现了如下几个接口:
  - **1.IBasicViewAdapter**  提供界面的基本元素, 按需实现这个适配器的接口,就可生成你想要的界面;
  - **2.IViewCommonBehavior** 该接口定义了界面具有哪些行为能力,我们可以具体看一下这个接口定义:
  ```java
public interface IViewCommonBehavior extends 
	  IHeaderViewBehavior,
	  IAnimateBehavior,
	  IPullRefreshBehavior
	  {
	                /**
     * 设置界面视图元素是否可见
     *
     * @param elementCategory 界面视图类型
     * @param visible         true:可见  false:不可见
     */
    void setElementViewVisible(ElementView elementCategory, boolean visible);

    /**
     * 返回该元素的可见状态
     *
     * @param elementCategory 界面视图类型
     * @return true:可见  false:不可见
     */
    boolean isElementViewVisible(ElementView elementCategory);

    /**
     * 设置容器颜色
     *
     * @param res 颜色资源ID
     **/
    void setContainerBackgroundColor(@ColorInt int res);

    /**
     * 设置容器背景图片
     *
     * @param res 图片资源ID
     */
    void setContainerBackgroundResource(@DrawableRes int res);

    /**
     * 设置下拉刷新回调接口
     * @param listener
     */
    void setOnRefreshListener(OnRefreshListener listener);
	  }
  ```
根据接口的定义,我们可以看得出基类具有的功能. 它可以控制界面元素的显隐,可以设置背景颜色,同时继承了动画接口,下拉刷新接口,头部元素功能接口, 那它肯定具有动画功能,下拉刷新的功能还可以对头部元素作具体的控制了.  这些接口的具体定义请查看源码了, 下面介绍一下如何快搭建你的界面.

###三.快速搭建一个界面

####3.1 继承UI基类
```java
public class BasicSimpleActivity extends UIFrameBasicActivity {

}
```
####3.2 设置界面的统一背景
```java
    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
         this.setContainerBackgroundColor(getResources().getColor(R.color.ui_frame_ripple_color));
        
    }
```
**也可以调用这个接口**
> this.setContainerBackgroundResource(R.drawable.icon_background);
####3.3 添加一个头部元素
```java
    @Override
    public HeaderLayoutManager addHeaderView(IContainerManager container) {
         //使用UIFrame提供的默认头部视图
         return HeaderLayoutManager hlm = HeaderLayoutManager.buildLayout(container);
        //return HeaderLayoutManager.buildLayout(container, R.layout.layout_header);
    }
```
头部布局需要遵守几个约定,你才可以使用框架关于头部视图操作的API:
-  必需: 头部布局是三个TextView, 用来实现左中右三个部分的内容;
-  必需: 左中右TextView的id命名约定, ui_frame_header_left, ui_frame_header_center,ui_frame_header_right;
UIFrame层已定义了一个 ui_frame_common_header_layout.xml布局内容如下. 
默认使用的是这个xml,如果不能满足你的需求,你可以自已定制.  若想使用框架的api,需要遵守上面两个约定;
```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="60dp"
    android:background="#FFFFFF"
    >

    <TextView
        android:id="@+id/ui_frame_header_left"
        android:layout_width="wrap_content"
        android:layout_height="match_parent"
        android:text="返回"
        android:layout_marginLeft="10dp"
        android:drawablePadding="10dp"
        android:layout_alignParentLeft="true"
        android:textColor="#000000"
        android:gravity="center" />

    <TextView
        android:id="@+id/ui_frame_header_center"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="标题"
        android:textColor="#000000"
        android:layout_centerInParent="true"
        android:gravity="center" />

    <TextView
        android:id="@+id/ui_frame_header_right"
        android:layout_width="wrap_content"
        android:layout_height="match_parent"
        android:layout_alignParentRight="true"
        android:text="More"
        android:layout_marginRight="10dp"
        android:textColor="#000000"
        android:gravity="center" />
</RelativeLayout>

```

这三个TextView可以添加图片资源,基本适用所有的头部信息展示需求, 按照上面规定布局, 你就可以使用IHeaderViewBehavior中的接口. 
```java
public interface IHeaderViewBehavior {
    /**
     * 设置头部左边的文字
     * @param resource 字符资源ID
     * @return 返回当前的TextView对象
     */
    TextView setHeaderLeftText(@StringRes int resource);

    /**
     * 设置头部左边的文字
     * @param content 字符
     * @return 返回当前的TextView对象
     */
    TextView setHeaderLeftText(String content);

    /**
     * 设置头部左边的图片资源
     * @param resource 图片资源ID
     * @return 返回当前的TextView对象
     */
    TextView setHeaderLeftImage(@DrawableRes  int resource);

    /**
     * 设置头部中间的文字内容
     * @param resource 字符资源ID
     * @return 返回当前的TextView对象
     */
    TextView setHeaderCenterText(@StringRes int resource);

    /**
     * 设置头部中间的文字内容
     * @param content 字符
     * @return 返回当前的TextView对象
     */
    TextView setHeaderCenterText(String content);

    /**
     * 设置头部右边的文字内容
     * @param resource 字符资源ID
     * @return 返回当前的TextView对象
     */
    TextView setHeaderRightText(@StringRes int resource);

    /**
     * 设置头部右边的文字内容
     * @param content 字符
     * @return 返回当前的TextView对象
     */
    TextView setHeaderRightText(String content);

    /**
     * 设置头部右边的图片资源
     * @param resource 图片资源ID
     * @return 返回当前的TextView对象
     */
    TextView setHeaderRightImage(@DrawableRes  int resource);

    /**
     * 设置头部视图的点击事件
     * @param lister
     */
    void setOnHeaderClickLister(HeaderLayoutManager.OnHeaderViewClickListener lister);
}


```

例如:
```java
    @Override
    public HeaderLayoutManager addHeaderView(IContainerManager container) {
        HeaderLayoutManager hlm = HeaderLayoutManager.buildLayout(container, R.layout.layout_header);
        //在当前方法中, 只能这样使用,其它方法类似.
        hlm.setHeaderLeftImage(R.mipmap.arrow_left_normal);
        //添加完布局之后,可以调用activity的setHeaderLeftImage方法
        return  hlm;
    }
```
效果图如下:
![Alt text](./1497843136751.png)

如果上面接口无法满足你的要求, 你可以获得该布局对象自由处理你的逻辑需求;
```java
 HeaderLayoutManager hlm = HeaderLayoutManager.buildLayout(container, R.layout.layout_header);
 View view = hlm.getContentView();
```

####3.4 添加一个顶部视图
```java
    @Override
    public TopLayoutManager addTopView(IContainerManager container) {
        return TopLayoutManager.buildLayout(container, R.layout.layout_top);
    }
```
```xml
<?xml version="1.0" encoding="utf-8"?>
<TextView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="50dp"
    android:layout_gravity="center"
    android:background="#FF864A"
    android:gravity="center"
    android:textColor="#000000"
    android:padding="10dp"
    android:text="今日新闻:青海首次发现雪豹 两只幼崽都已半个月大小" />

```
效果图如下
![Alt text](./1497852014446.png)

####  3.5添加一个底部视图
```java
    @Override
    public BottomLayoutManager addBottomView(IContainerManager container) {
        BottomLayoutManager blm = BottomLayoutManager.buildLayout(container, R.layout.layout_simple_bottom);
        View v = blm.getContentView();
        new TabViewHolder((LinearLayout) v,this);
        return blm;
    }
```

布局文件如下
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="75dp"
    android:orientation="horizontal"
    android:gravity="center"
    android:background="#FFFFFF"
    >

    <TextView
        android:id="@+id/home"
        android:layout_width="0dp"
        android:layout_height="match_parent"
        android:layout_weight="1"
        android:layout_gravity="center"
        android:gravity="center"
        android:padding="5dp"
        android:textColor="#000000"
        android:text="首页" />

    <TextView
        android:id="@+id/invert"
        android:layout_width="0dp"
        android:layout_height="match_parent"
        android:layout_weight="1"
        android:layout_gravity="center"
        android:gravity="center"
        android:padding="5dp"
        android:textColor="#000000"
        android:text="投资" />

    <TextView
        android:id="@+id/set"
        android:layout_width="0dp"
        android:layout_height="match_parent"
        android:layout_weight="1"
        android:layout_gravity="center"
        android:gravity="center"
        android:padding="5dp"
        android:textColor="#000000"
        android:text="设置" />
</LinearLayout>

```
其它代码不贴了直接看效果

![Alt text](./1497860421888.png)

#### 3.6 添加一个中间视图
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
效果图如下

![Alt text](./1497864119389.png)

然后点击投资这一项, 让它弹出遮罩层
```java
 setElementViewVisible(ElementView.CenterMaskView,!isElementViewVisible(ElementView.CenterMaskView));

animateY(ElementView.CenterMaskView,Easing.EasingAnimation.EaseInOutQuart,1000);
                
```
![Alt text](1497864240165.png)

####3.7 添加一个全屏对话框

```java
    @Override
    public FullScreenLayoutManager addDialogView(IContainerManager container) {
        FullScreenLayoutManager fsm = FullScreenLayoutManager.buildLayout(container, R.layout.layout_dialog, AbstractLayoutManager.Layer.LAYER_DIALOG_SCREEN);
        View view = fsm.getContentView();
        view.findViewById(R.id.ok_button_of_dialog).setOnClickListener(this);
        //fsm.setVisible(View.GONE);
        return fsm;
    }
```

#### 3.8 PullReFresh功能的支持
```java
   @Override
    public CenterLayoutManager addCenterView(IContainerManager container) {
        //如果需要pullrefresh功能, 这里调用的构造方法不一样而已;
        return CenterLayoutManager.buildPullRefreshLayout(container);
    }
```
#### 3.9 添加伴随视图
伴随视图可以和PullRefresh一起滚动,用来实现ListView和其它视图可以一起滚动的需求;
PullReresh和伴随视图一定是配对使用才有效;
```java
    @Override
    public void addCompanionScrollableHeader(CenterLayoutManager container) {
        container.addCompanionScrollableHeader(R.layout.layout_companion_header);
    }

    @Override
    public void addCompanionScrollableFooter(CenterLayoutManager container) {
        container.addCompanionScrollableFooter(R.layout.layout_companion_footer);
    }
    
    @Override
    public void onCompanionViewAddFinished(CenterLayoutManager container) {
        //可以在这个方法中获得ListView添加数据, 
        //如果要使用GridView可以用在伴随视图中添加,框架默认是提供ListView视图.
        ListView listview = container.getListView();
        List<String> list = new ArrayList<>();
        for (int i = 0; i < 15; i++) {
            list.add("测试的" + i);
        }
        listview.setAdapter(new ArrayAdapter<>(this, android.R.layout.simple_list_item_1, list));
    }
```
![Alt text](1497864973239.png)

### 四.动画的支持

针对视图元素框架支持基本的动画展示功能, 如果不能满足你的需求可以在基础上扩展;
需要注意的地方:
- Top,Bottom,Header这几个元素的布局高需要wrap_content才能正常展示动画效果;
目前支持如下动画接口:
```java
public interface IAnimateBehavior {
    /**
     * 针对该视图进行Y轴动画
     *
     * @param elementCategory 界面视图元素类型
     * @param duration
     */
    void animateY(ElementView elementCategory, long duration);

    /**
     * 针对该视图进行X轴动画
     *
     * @param elementCategory 界面视图元素类型
     * @param duration
     */
    void animateX(ElementView elementCategory, long duration);

    /**
     * 针对该视图进行XY轴动画
     *
     * @param elementCategory 界面视图元素类型
     * @param xDuration        x轴动画时间
     * @param yDuration        y轴动画时间
     */
    void animateXY(ElementView elementCategory, long xDuration, long yDuration);

    /**
     * 针对该视图进行Y轴动画
     *
     * @param elementCategory 界面视图元素类型
     * @param easing          动画效果类型 参见{@link com.xn.uiframe.animation.Easing.EasingAnimation}
     * @param duration
     */
    void animateY(ElementView elementCategory, Easing.EasingAnimation easing, long duration);

    /**
     * 针对该视图进行X轴动画
     *
     * @param elementCategory 界面视图元素类型
     * @param easing          动画效果类型 参见{@link com.xn.uiframe.animation.Easing.EasingAnimation}
     * @param duration
     */
    void animateX(ElementView elementCategory, Easing.EasingAnimation easing, long duration);

    /**
     * 针对该视图进行XY轴动画
     *
     * @param elementCategory 界面视图元素类型
     * @param easing          动画效果类型 参见{@link com.xn.uiframe.animation.Easing.EasingAnimation}
     * @param xDuration        x轴动画时间
     * @param yDuration        y轴动画时间
     */
    void animateXY(ElementView elementCategory, Easing.EasingAnimation easing, long xDuration, long yDuration);
}

```

下面代码演示如何添加一个全屏对话框视图, 其它全屏视图LoadView,ErrorView类似.
```java
 @Override
    public void onTabSelected(int index) {
        switch (index){
            case 1:
                setElementViewVisible(ElementView.CenterMaskView,!isElementViewVisible(ElementView.CenterMaskView));
                animateY(ElementView.CenterMaskView,Easing.EasingAnimation.EaseInOutQuart,1000);
                break;
            case 2:
                setElementViewVisible(ElementView.TopView,!isElementViewVisible(ElementView.TopView));
                if(isElementViewVisible(ElementView.TopView)) {
                    animateX(ElementView.HeaderView, Easing.EasingAnimation.EaseOutCubic, 800);
                    animateY(ElementView.TopView, Easing.EasingAnimation.EaseOutCubic, 5800);
                }
                break;
        }
    }
```





