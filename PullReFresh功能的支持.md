#### PullReFresh功能的支持
```java
   @Override
    public CenterLayoutManager addCenterView(IContainerManager container) {
        //CenterLayoutManager.buildGeneralLayout(container,layoutID);//不带ListView
        //如果需要pullrefresh功能, 这里调用的构造方法不一样而已;
        return CenterLayoutManager.buildPullRefreshLayoutWithListView(container);
    }
```
#### 添加伴随视图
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