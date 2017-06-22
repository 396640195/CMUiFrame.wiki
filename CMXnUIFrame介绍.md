  **CMXnUIFrame** 为Common  XiaoNiu UI Frame 的简称(**下文简称为UIFrame**),  针对安卓应用UI开发的共性进行了封装, 界面的主要组成部分有:Header,Top,Center,Bottom,Dialog,ErrorShow, 一个完整的移动端app的界面基本全都是由这些部分组成,  所有元素当然是可选. 那么CMXnUiFrame针对这些界面元素进行了抽象封装,主要有这么一些层级管理器:
  - **头部布局管理** HeaderLayoutManager  管理界面头部布局
  - **顶部布局管理** TopLayoutManager  管理界面顶部布局
  - **中间内容布局管理** CenterLayoutManager  管理界面中间内容区域视图布局
  - **中间覆盖层布局管理** CenterMaskLayoutManager 管理中间内容视图覆盖布局,用来实现特殊场景展示信息
  - **对话框布局管理** DialogLayoutManager 对话框布局管理
  - **全屏布局管理** FullScreenLayoutManager  全屏信息展示布局管理类似DialogLayoutManager



**在此框架之下开发UI, 有如下几个优点:**
- 1.可以大大提升界面开发效率,很多重复工作可以写一次整个项目复用
- 2.在开发之初就已经为你做了最大布局层级优化,提升了应用效率;
- 3.抽象了应用层常用的场景, 可以动态定制界面元素;
- 4.你只需给定一个你关心的最小单元的layout布局文件即可, 且不影响布局层级; 
      layout可以是一个View,不一定是容器;