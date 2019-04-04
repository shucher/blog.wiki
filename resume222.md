


是什么？
一个类Jira的问题需求跟踪工具，前端基于reactjs＋redux、后端基于php laravel-framework。前端代码库：actionview-fe。

我们实际开发过程一直在用Jira进行任务管理和Bug跟踪，除了采购License价格不菲外，使用过程中觉得Jira还是有点重、全局方案配置到了后期越来越难维护、页面体验也不像现在流行的SPA那么好，所以有了做ActionView的想法。



使用人员：
研发：
- 可查看：
可查看全部问题/未解决的/分配给我的/我报告的/我关注的/经办人是我的/最近增加的/最近更新的
进入项目中心，查看自己参与的项目
可切换不同项目，查看项目情况（概要，问题，看板，活动，模块，版本，文档，Wiki，成员）
可查看项目配置概要（问题类型，问题优先级，项目角色）
可查看问题单记录（状态，等等）

- 可操作：
处理问题单（改变状态，关注问题单，创建子任务，转换为子任务）



测试，质量管理团队，项目经理



功能：

配置方案
支持用户创建项目和定义属于项目自己的配置方案，实现全局配置方案和本地配置方案的完美结合。

工作流
各项目不仅可引用系统工作流，同时可自定义自己的工作流，工作流的每一步可进行精细控制，确保正确的人在正确的时间执行正确的操作。

看板
支持Scrum敏捷开发和看板方法，通过看板轻松实现任务、需求、Bug的管理跟踪。

权限控制
完备的权限控制模型，可自定义角色，不仅可给用户授权，同时支持给用户组授权。

问题评论
用户针对问题发表评论，同时可@项目组其他成员。

工作日志
用户可在问题上填写工作日志。

文档分享
团队成员可分享和查找工作所需的资料文档。

通知方案
灵活可定制的消息通知方案。

LDAP
支持基于LDAP用户的同步和认证。

系统集成
通过WebHook集成GitHub和GitLab。

Docker
支持Docker安装。



技术栈
前端: reactjs+redux 后端: php/laravel




用Git做版本管理，用Junit来做单元测试，用Jira来做bug管理，在代码上线前，我们还会用Sonar来扫描代码，如果发现一些可改进点，比如Junit覆盖率不高，我们会及时改正。

第一，介绍项目的背景，比如客户是谁，是要干什么的，分哪些模块，大致的工期是多少。这部分大家其实已经写在简历里了，这里就简要叙述下，无需详细，因为面试官不会过多关注这个项目的需求，而是关注你是如何在这个项目用到和本岗位相关的技术的。

第二，介绍你做的模块里用到了哪些技术？以及有哪些亮点，这里需要提及的技术和亮点最好要和职位要求相一致。而且，面试官有可能会问你提到的技术的细节，也就是说，你宁可只讲你非常熟悉的技术，而别提你不熟悉的技术。具体地，在介绍完项目背景后，大家可以采用如下的样式来介绍在这个项目里用到的技术。

在这个项目里，我们用到了Spring MVC，具体而言，用到了拦截器和AOP组件，在数据库层面，我们用到Oracle，其中最多的数据表里大概有2千万条数据，所以我在项目里还做了SQL调优的工作。在代码里，我们还用到了诸如ArrayList和HashMap等的集合对象。这个项目对内存有一定的要求，所以我还做了些内存调优的工作。

第三，可以介绍下这个项目的开发方式，以及在项目管理方面用到的软件，比如可以这样说：

这个项目我们采用了敏捷开发的方式（点到为止即可，如果面试官感兴趣，会继续提问），在项目管理方面，我们用Maven来管理项目，用Git做版本管理，用Junit来做单元测试，用Jira来做bug管理，在代码上线前，我们还会用Sonar来扫描代码，如果发现一些可改进点，比如Junit覆盖率不高，我们会及时改正。

大家会发现，这些话在简历中都有，但面试官未必能注意这些细节，所以在面试时，大家还是有必要口头说下。而且，这里大家是在介绍项目，所以说出各个关键点即可，没必要偏离这个主题去详细介绍敏捷开发以及各种项目管理软件的细节。

我们这里是拿Spring MVC的项目举例，如果大家要介绍其他类型的项目，也可以根据如下两个要点来准备（因为重要，所以这两个要点我们已经重复多次了，所以请大家务必重视）。

第一，尽可能多地提到职位描述里给出的技能点，并且在此基础上，适当地介绍些在这个项目里你能拿得出手的而且别人未必有的亮点。

第二，在介绍时，点到为止即可，因为此时是在介绍项目，所以如果过于展开的话会喧宾夺主，从而偏离“介绍项目”这个
--------------------- 
作者：xyzoqp100 
来源：CSDN 
原文：https://blog.csdn.net/e8196417ping/article/details/80133600 
版权声明：本文为博主原创文章，转载请附上博文链接！



1.该项目大量应用了vue2.0框架布局

2.还运用了es6新语法进行编译，同时进行组件化

3.通过AJAX获取后数据，并进行数据解析，再到页面进行展示




npm config set https-proxy "http://sWX474538:shucher0422!!@openproxy.huawei.com:8080/"

 npm config set https-proxy http://username:pawword@server:port

npm config set https-proxy https://username:sWX474538@shucher0422!!.huawei.com:8080

"http://name:password@openproxy.huawei.com:8080/"

npm config set registry http://dg.artifact.huawei.com/artifactory/api/npm/npm-all/




? Generate project in current directory? Yes
   vue-cli · Failed to download repo vuejs-templates/webpack: tunneling socket
could not be established, cause=write EPROTO 27016:error:1408F10B:SSL routines:ssl3_get_record:wrong version number:openssl\ssl\record\ssl3_record.c:252:




实现了问题跟踪平台
实现了多用户权限认证
实现了消息通知


webpack结合预编译与postcss实现css构建

苏打：
webpack实现增量更新构建方案

实现优化，减少页面请求时间，提升用户体验


跨域请求地理定位信息




license统计工具
vue,vuex,element-ui,axios,vue-axios,echarts,mockjs,popper.js,vue-i18



























