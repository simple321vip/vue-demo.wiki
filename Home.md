Welcome to the vue-demo wiki!
最近项目需要学习了以下vue和element，把一些技术实现做成了一个小demo，没样式和业务逻辑。
参照：http://fcjyw.dlhitech.gov.cn/index.shtml
# 功能一：布局
布局采用element Container 布局容器来做的
# 功能二：权限展示
根据不同的用户权限，侧导航栏显示的任务不同，主要通过用户登录返回来的组织id，在对应路由meta里面查找，有的话就把路由设置到store里，并写好相应的getters，在sidebar里做有权限路由循环显示。
# 交易信息统计采用Echrt组件。