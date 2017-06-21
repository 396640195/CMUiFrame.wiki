#### 添加一个头部元素
```java
  @Override
    public HeaderLayoutManager addHeaderView(IContainerManager container) {
        //HeaderLayoutManager hlm = HeaderLayoutManager.buildLayout(container, R.layout.layout_header);
        HeaderLayoutManager hlm = HeaderLayoutManager.buildLayout(container);
        Drawable drawable = getResources().getDrawable(R.mipmap.arrow_left_normal);
        drawable.setBounds(0,0,(int)(drawable.getMinimumWidth()*0.8),(int)(drawable.getMinimumHeight()*0.8));
        hlm.setHeaderLeftDrawable(drawable);
        return  hlm;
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
     * 设置头部左边的图片资源
     * @param drawable 图片Drawable
     * @return 返回当前的TextView对象
     */
    TextView setHeaderLeftDrawable(Drawable drawable);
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
     * @param content 字符资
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
     * 设置头部左边的图片资源
     * @param drawable 图片Drawable
     * @return 返回当前的TextView对象
     */
    TextView setHeaderRightDrawable(Drawable drawable);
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