```java
        @Override
    public BottomLayoutManager addBottomView(IContainerManager container) {
        BottomLayoutManager blm = BottomLayoutManager.buildLayout(container, R.layout.layout_simple_bottom);
        View view = blm.getContentView();
        mTabViewHolder = new TabViewHolder((LinearLayout) view, this, this);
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