`    @Override`
    `public HeaderLayoutManager addHeaderView(IContainerManager container) {`
        `//HeaderLayoutManager hlm = HeaderLayoutManager.buildLayoutManager(container, R.layout.layout_header);`
        `HeaderLayoutManager hlm = HeaderLayoutManager.buildLayoutManager(container);`
        `Drawable drawable = getResources().getDrawable(R.mipmap.arrow_left_normal);`
        `drawable.setBounds(0, 0, (int) (drawable.getMinimumWidth() * 0.8), (int) (drawable.getMinimumHeight() * 0.8));`
        `hlm.setHeaderLeftDrawable(drawable);`
        `return hlm;`
    `}`