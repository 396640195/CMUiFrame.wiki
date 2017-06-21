### 二.UI开发之基类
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
