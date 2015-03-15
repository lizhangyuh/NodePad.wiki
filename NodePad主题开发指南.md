## 介绍 ##

NodePad是基于`express`和`mongoose`的node.js开源博客框架，提供可视化的编辑器，使用Markdown写作，具有简单便捷的内容编辑功能和良好统一的内容展示功能。为了让NodePad更好的实现你心目中的个人博客，提高可定制性，NodePad提供自定义主题功能。你只需要知道`HTML`、`CSS`的使用（如果你会`Javascript`，你可以做出更酷的主题。当然，你要是使用过`EJS`并且是`node.js`开发者，制作NodePad主题对你来说易如反掌），而不需要知道后台node.js代码如何实现，就能利用下面给出的API来编写一个属于你的NodePad主题。

## 技术说明（可略过） ##

NodePad使用EJS模板引擎，EJS是一个JavaScript模板库，用来从JSON数据中生成HTML字符串。EJS会带给你明确、维护性良好的HTML代码结构，使我们集中注意力在HTML和CSS上，这有利于我们自定义主题的开发。有关EJS的使用，下面会详细解说，你也可以到EJS[官网](http://www.embeddedjs.com/)了解如何使用。

## 目录结构 ##

主题文件夹存放位置：`/public/themes/`,主题文件夹名字以`NPT_`开头，主题文件夹拷贝到指定目录下后可到控制台设置，控制台会自动加载，选择主题后保存生效， 无需重新部署项目。

NodePad默认主题为：`NPT_JerryLee_1.0`。开发主题时请参照默认主题开发，主题文件夹内包 括css、javascript、font以及ejs文件。结构如下：
  
![主题目录结构](http://geekwallwordpress.b0.upaiyun.com./2014/11/Cfakepath主题目录结构201411051305.jpg)

## EJS模板的使用 ##

主题文件夹下的扩展名为ejs的文件就是EJS模板文件，其实质是HTML，只是嵌入了从后台传到前端的json数据而已。我们可以先利用HTML和CSS先来把自己要实现的页面写出来，例如：

    <html>
	<body>
	 	<p>hello,NodePad!</p>
	</body>
    </html>

这里的内容都是在HTML里面固定好的，如果我们想根据后台数据来改变内容呢？假设这里“NodePad”是我们要根据后台来改变的，假设后台传来的变量名为`blogname`，而这个变量的值是“NodePad”，那么这样来改写：

    <html>
	<body>
	 	<p>hello,<%= blogname%>!</p>
	</body>
    </html>

我们用`<%= %>`把变量包起来，当我们访问这个页面的时候变量自然会被解析出来。

另外，当我们在这里把“=”换成“-”时，变量的内容如果是HTML代码的话，HTML将被解析出来，相反，使用“=”则不会按照HTML解析，而是被作为字符串。比如变量html的值是`<span>hello</span>`，那么`<%= html%>`显示的是`<span>hello</span>`，而`<%- html%>`显示的是`hello`。

更深一步，ejs的语法和js基本一致，只是代码段需要使用`<% %>`包起来，比如下面的循环语句：

    <% for(var i=0; i<supplies.length; i++) {%>
	  <li><%= supplies[i] %></li>
    <% } %>

if语句使用也类似，这里不多赘述，可以通过阅读默认主题代码学习更多的EJS语法，同时还可以求助于搜索引擎。

## 主题API ##

知道如何使用EJS模板引擎后，我们来了解各个页面我们都提供哪些数据，编写模板时时请严格按照这里提供的API来读取数据，否则页面无法正常显示。（目前，后端只提供了各页面的基本数据，如需更多的数据请自行修改后端代码。）

先来介绍通用的几个API，也就是说这几个数据是每个页面都会返回的，所以你能在任何页面（`login和reg页面没有acitive`）调用它们：

    {
	    "title" : 页面标题,
	    "active" : 当前访问的页面层级
	              （域名后面第一个参数，例如http://localhost/a的a）,
	    "user" : session中的user信息，未登录为null,
	    "settings":{
		    "starttime" : 博客创建时间，型如"2014-11-5 1:15",
		    "blogname" : 博客名称,
		    "subtitle" : 博客副标题,
		    "intro" : 博客简介,
		    "theme" : 当前使用主题，型如"JLT_JerryLee_1.0",
		    "limit" : 博客页面显示文章数
    }

接下来的API将不会再写出以上的数据，但每个页面都能访问以上数据：

about.ejs（关于页面）:

    {
         about:{
	        "title" : 文章标题,
	        "edittime" : {
		        "date" : 修改时间戳时间戳,
		        "minute" : 最后修改时间，形如"2014-11-5 22:35"
	        },
	        "post" : 文章正文
         }
    }

achieves.ejs（文章归档页面）:

    {
         "archiveTimes"：所有文章归档时间（数组）,
         "archive"：当前归档页面的归档时间,
         "tags":所有标签,
         "total":该归档下的文章数量,
         "page":当前所在页,
         "isFirst":是否在第一页(boolean),
         "isLast":是否在最后一页(boolean),
         "posts"(数组):[{
                "title" : 文章标题,
                "post" : 文章正文（HTML格式）,
                "textpost" : 文章正文摘要（纯文本，340字符）,
                "author":作者,
                "archiveTime":文章归档时间，型如："Nov 2014",
                "tags":文章标签（数组）,
                "comments"(数组):
                    [{
                              "time" : 发表时间，型如"2014-11-5 23:24",
                              "content":评论内容,
                              "name":评论人昵称
                    }],
	        "edittime" : {
		        "date" : 修改时间戳时间戳,
		        "minute" : 最后修改时间，形如"2014-11-5 22:35"
	        },
                "time" : {
		        "date" : 发布时间戳时间戳,
		        "minute" : 发布时间，形如"2014-11-5 22:35"
	        }
         }]
    }

blog.ejs（博客文章列表）:

    {
         "archiveTimes"：所有文章归档时间（数组）,
         "tags":所有标签,
         "total":该归档下的文章数量,
         "page":当前所在页,
         "isFirst":是否在第一页(boolean),
         "isLast":是否在最后一页(boolean),
         "posts"(数组):[{
                "title" : 文章标题,
                "author":作者,
                "post" : 文章正文（HTML格式）,
                "firstimg" : 正文第一张图片（格式：src="...",没有则为null）,
                "textpost" : 文章正文摘要（纯文本，340字符）,
                "archiveTime":文章归档时间，型如："Nov 2014",
                "tags":文章标签（数组）,
                "comments"(数组):
                    [{
                              "time" : 发表时间，型如"2014-11-5 23:24",
                              "content":评论内容,
                              "name":评论人昵称
                    }],
	        "edittime" : {
		        "date" : 修改时间戳时间戳,
		        "minute" : 最后修改时间，形如"2014-11-5 22:35"
	        },
                "time" : {
		        "date" : 发布时间戳时间戳,
		        "minute" : 发布时间，形如"2014-11-5 22:35"
	        },
	        "pv" : 文章阅读数
         }]
    }

err.ejs（错误信息页面）:

    {
         "error"：错误信息
    }

index.ejs（博客首页）:

    { 
         "post":{
               "title" : 文章标题,
               "author":作者,
               "post" : 文章正文（HTML格式）,
               "textpost" : 文章正文摘要（纯文本，340字符）,
               "archiveTime":文章归档时间，型如："Nov 2014",
               "tags":文章标签（数组）,
               "comments"(数组):
                      [{
                             "time" : 发表时间，型如"2014-11-5 23:24",
                             "content":评论内容,
                             "name":评论人昵称
                      }],
              "edittime" : {
                      "date" : 修改时间戳时间戳,
                      "minute" : 最后修改时间，形如"2014-11-5 22:35"
                },
               "time" : {
	               "date" : 发布时间戳时间戳,
	               "minute" : 发布时间，形如"2014-11-5 22:35"
                }
          }

    }

post.ejs（文章页面）:

    {
          "archiveTimes"：所有文章归档时间（数组）,
          "author":{
               "name":作者名称,
               "weibo":微博地址,
               "email":电子邮箱地址
          },
          "tags":所有标签,
          "post":{
               "title" : 文章标题,
               "author":作者,
               "post" : 文章正文（HTML格式）,
               "firstimg" : 正文第一张图片（格式：src="...",没有则为null）,
               "archiveTime":文章归档时间，型如："Nov 2014",
               "tags":文章标签（数组）,
               "comments"(数组):
                      [{
                             "time" : 发表时间，型如"2014-11-5 23:24",
                             "content":评论内容,
                             "name":评论人昵称
                      }],
              "edittime" : {
                      "date" : 修改时间戳时间戳,
                      "minute" : 最后修改时间，形如"2014-11-5 22:35"
                },
               "time" : {
	               "date" : 发布时间戳时间戳,
	               "minute" : 发布时间，形如"2014-11-5 22:35"
                },
                "pv" : 文章阅读数
          }
    }

tags.ejs（标签页面）:

    {
         "archiveTimes"：所有文章归档时间（数组）,
         "tag"：当前标签面的标签,
         "tags":所有标签,
         "total":该归档下的文章数量,
         "page":当前所在页,
         "isFirst":是否在第一页(boolean),
         "isLast":是否在最后一页(boolean),
         "posts"(数组):[{
                "title" : 文章标题,
                "author":作者,
                "post" : 文章正文（HTML格式）,
                "textpost" : 文章正文摘要（纯文本，340字符）,
                "archiveTime":文章归档时间，型如："Nov 2014",
                "tags":文章标签（数组）,
                "comments"(数组):
                    [{
                              "time" : 发表时间，型如"2014-11-5 23:24",
                              "content":评论内容,
                              "name":评论人昵称
                    }],
	        "edittime" : {
		        "date" : 修改时间戳时间戳,
		        "minute" : 最后修改时间，形如"2014-11-5 22:35"
	        },
                "time" : {
		        "date" : 发布时间戳时间戳,
		        "minute" : 发布时间，形如"2014-11-5 22:35"
	        }
         }]
    }

剩下来的就是登录和注册页面了，它们输出变量的情况如下：

reg.ejs（注册页面）:

    { 
          /*只包含title、settings*/
    }

login.ejs（登录页面）:

    { 
          /*只包含title、settings*/
    }

但是注意，我们提交from数据时，应该注意input的name值，这样后台才能顺利取到值，下面是登录、注册以及评论的页面的name命名规范：

reg.ejs:

    用户名：username
    密码：password
    确认密码：repassword
    昵称：name
    E-mail：email
    微博地址:weibo

login.ejs:

    用户名：username  
    密码：password

post.ejs(评论模块):

    昵称：name
    评论内容：content

以上就是NodePad的主题API，请制作主题时务必根据此规则来获取数据。

最后，如果还有什么疑问和建议欢迎反馈：

E-mail：**lizhangyuh@gmail.com**  
NodePad交流群：**391403598**