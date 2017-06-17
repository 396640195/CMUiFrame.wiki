第一: 继承框架类 UIFrameBasicActivity
`public class BasicSimpleActivity extends UIFrameBasicActivity`

第二: 添添界面元素的布局文件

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