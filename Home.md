Welcome to the vue-demo wiki!
最近项目需要学习了以下vue和element，把一些技术实现做成了一个工程，是关于一个地区的房地产信息的统合。
参照：http://fcjyw.dlhitech.gov.cn/index.shtml
对该网站重新进行了页面设计和业务清洗。
# 功能一：布局
布局采用element Container 布局容器来做的
# 功能二：权限展示
根据不同的用户权限，侧导航栏显示的任务不同，主要通过用户登录返回来的组织id，在对应路由meta里面查找，有的话就把路由设置到store里，并写好相应的getters，在sidebar里做有权限路由循环显示。
# 交易信息统计采用Echrt组件。
该部分内容可以通过定时爬虫进行数据抓取。
# 登录功能
从用token认证机制，存放到本地cookie，localStorage，Vue Store里面，对于不同场景，减少同一台机器的不必要的多次认证。