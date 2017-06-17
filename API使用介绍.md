第一: 继承框架类 UIFrameBasicActivity
`public class BasicSimpleActivity extends UIFrameBasicActivity`

第二: 添添界面元素的布局文件

   按需覆盖基类中的如下方法，添加你需要的界面元素;
`@Override
    public HeaderLayoutManager addHeaderView(IContainerManager container) {
        return HeaderLayoutManager.buildLayout(container, R.layout.layout_header);
    }

    @Override
    public TopLayoutManager addTopView(IContainerManager container) {
        return TopLayoutManager.buildLayout(container, R.layout.layout_top);
    }

    @Override
    public BottomLayoutManager addBottomView(IContainerManager container) {

        BottomLayoutManager blm = BottomLayoutManager.buildLayout(container, R.layout.layout_bottom);
        View v = blm.getContentView();

        v.findViewById(R.id.button_of_header_control).setOnClickListener(this);
        return blm;
    }

    @Override
    public CenterLayoutManager addCenterView(IContainerManager container) {
        CenterLayoutManager clt = CenterLayoutManager.buildGeneralLayout(container,R.layout.layout_center);
        return clt;
    }

    @Override
    public CenterMaskLayoutManager addCenterMaskView(IContainerManager container) {
        CenterMaskLayoutManager clt = CenterMaskLayoutManager.buildLayout(container,R.layout.layout_center_mask);
        clt.getContentView().setVisibility(View.GONE);
        return clt;
    }

    @Override
    public FullScreenLayoutManager addDialogView(IContainerManager container) {
        FullScreenLayoutManager fsm = FullScreenLayoutManager.buildLayout(container, R.layout.layout_dialog,      AbstractLayoutManager.Layer.LAYER_DIALOG_SCREEN);
        View view = fsm.getContentView();
        view.findViewById(R.id.ok_button_of_dialog).setOnClickListener(this);
        view.setVisibility(View.GONE);
        return fsm;
    }

    @Override
    public FullScreenLayoutManager addLoadingView(IContainerManager container) {
        FullScreenLayoutManager fullScreenLayoutManager = FullScreenLayoutManager.buildLayout(container,  R.layout.layout_loading_view, AbstractLayoutManager.Layer.LAYER_LOAD_SCREEN);
        View view = fullScreenLayoutManager.getContentView();
        view.findViewById(R.id.ok_button_of_load_view).setOnClickListener(this);
        view.setVisibility(View.GONE);
        return fullScreenLayoutManager;
    }`

第三: 对指定元素显示控制

` setElementViewVisible(ElementView.DialogView, isElementViewVisible(ElementView.DialogView) ? false : true);`

第四: 对指定布局元素动画
` animateX(ElementView.CenterView, Easing.EasingAnimation.EaseOutBounce, 1500);
 animateY(ElementView.CenterView, 1500);`

第五:需要PullRefresh功能;
` @Override
    public CenterLayoutManager addCenterView(IContainerManager container) {
        return CenterLayoutManager.buildPullRefreshLayout(container);
    }`
第六:　需要头部和底部跟随PullRefresh一起滚动的元素
`@Override
    public void addCompanionScrollableHeader(CenterLayoutManager container) {
        container.addCompanionScrollableHeader(R.layout.layout_companion_header);
    }

    @Override
    public void addCompanionScrollableFooter(CenterLayoutManager container) {
        container.addCompanionScrollableFooter(R.layout.layout_companion_footer);
    }`

第七: 获得PullRefresh布局中的ListView
`    @Override
    public void onCompanionViewAddFinished(CenterLayoutManager container) {
        ListView listview = container.getListView();
        List<String> list = new ArrayList<>();
        for (int i = 0; i < 15; i++) {
            list.add("测试的" + i);
        }
        listview.setAdapter(new ArrayAdapter<>(this, android.R.layout.simple_list_item_1, list));
    }`

第八: 需要在中间布局元素之上加一层展示无数据，网络错误等信息的层级
`@Override`
    `public CenterMaskLayoutManager addCenterMaskView(IContainerManager container) {`
        `CenterMaskLayoutManager clt = CenterMaskLayoutManager.buildLayout(container,R.layout.layout_center_mask);`
        `clt.getContentView().setVisibility(View.GONE);`
        `return clt;`
    `}`

                `setElementViewVisible(ElementView.CenterMaskView,true);`
                `animateY(ElementView.CenterMaskView, Easing.EasingAnimation.EaseOutBounce, 1000);`