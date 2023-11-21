wiki!

# cas权限
org.jasig.cas.client
https://www.jianshu.com/p/61c20a94c873

# jquery,layui
# com.ucap.gz 
使用spring
多数据源，DruidDataSource + jdbc ，
auth： org.jasig.cas.client
短信sms： 用软维提供的JAVA接口信息（短信，彩信）调用API
调度


# META-INF
```xml
这段代码是一个Java EE（Enterprise Edition）应用的部署描述符（Deployment Descriptor）。它是用XML编写的，用于配置Java EE应用的行为。部署描述符包含了如何部署和配置应用模块的信息，这些信息用于应用服务器来正确运行应用。

这段代码中的主要元素如下：

<application>：这是部署描述符的根元素，它定义了应用的版本和相关的XML模式。
<module>：这个元素定义了应用中的一个模块。在这个例子中，模块的id是"appmanager-Web"。
<web>：这个元素用于定义Web模块的特定设置。
<web-uri>：这个元素定义了Web模块的位置。在这个例子中，Web模块的WAR（Web Application Archive）文件名是"web.war"。

<context-root>：这个元素定义了Web模块的上下文根。在这个例子中，上下文根是"appmanagerWeb"，这意味着你可以通过访问"http://<服务器名>:<端口>/appmanagerWeb"来访问这个Web应用。

这段代码通常是放在Java EE应用的WAR文件中的META-INF目录下的application.xml文件中。当你将WAR文件部署到Java EE应用服务器（如Tomcat、GlassFish、WebLogic等）时，应用服务器会读取这个文件，以获取如何配置和运行应用的信息。
```
