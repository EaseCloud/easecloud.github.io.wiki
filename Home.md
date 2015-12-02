佛山市逸云计算机科技有限公司
-------------------------

[逸云科技](http://www.easecloud.cn)成立于2014年3月12日，目前主营方向是计算机软件及互联网开发，以及 CAD 工业制图自动化。

方向：WEB/HTML5/微信/Hybrid App/ERP/CAD/AutoLISP

### 关于逸云科技的 GitHub

这个仓库主要是用于员工内部的交流，用于形成公司的代码库，这包含两部分：

1. 将好用的轮子直接 fork 过来；
2. 我们自己产生好用的轮子；

逸云科技在这里的一切努力，都是为了提高团队（包括其他致力于同一个技术范畴的团队）的生产质量以及效率，因此我们采用开源的方式来做这个仓库，欢迎我们的员工以及其他朋友来使用以及贡献到我们的仓库中。

### 下面是进程中和计划的轮子开发列表

#### 1. Excel HTTP SDK (phpexcel-api)

项目链接：<https://github.com/EaseCloud/phpexcel-api>

定义一种语言 xlscript，通过 [PHPExcel](https://github.com/PHPOffice/PHPExcel) 接口，提供一个 HTTP 的服务。向这个服务 POST 提交一个 xlscript 的脚本，以及一个原始的 excel 文件模板（可选），就可以在原始的 excel 文件模板基础上，根据 xlscript 的脚本进行填充等各种处理，完成后直接响应一个 excel 文件下载的响应。

有这个项目之后，其他任何的 WEB 项目，无论何种语言或者前后端，都可以实现 Excel 的导出。

xlscript 的语法尽量简单，但是应当覆盖 PHPExcel 尽量多的接口：

```
FILL|A1|Hello
FILL|A2|World!
```

#### 2. jquery.form.js

项目链接：<https://github.com/EaseCloud/jquery.formdata.js>

#### 3. WP Wechat

###### 计划添加功能

+ 管理员订阅调试功能（设置管理员，可以收到 $wx->report($msg)）的调试消息
+ 帮助菜单功能：添加快捷功能 @??? 等操作的指引
+ 公众号会话功能（通过 @user keyword 查找用户，@u{$id} 建立会话，@exit 关闭会话，会话建立后双方发的消息都会转发给另一方。
+ 菜单管理功能
+ 多公众号管理功能

#### 4. jquery.ajaxcache.js

用于提高 Restful API 的网络效率，允许从客户端缓存 api 的 ajax 请求。

本插件目标是大幅提升 SPA 单页网页应用的效率和体验，避免频繁的 api 请求。

使用优先队列对缓存数据进行优先存储，丢弃命中率低的缓存。

#### 5. jquery image processor

使用 deferred 和 web worker 封装 CamanJS 以及前端图片压缩等功能。

#### 6. HTTP watermark proxy

提供一个自动加水印的文件代理，自动响应图片的请求，在图片上面添加水印然后响应，并管理缓存，此插件部署后可以供 Apache 或 Nginx 等自动调用。

#### 7. CAD Render

+ AutoLISP 渲染器（编译语法分析）
  + 渲染 SVG
  + 渲染 3D 图
  + 渲染 DWG 文件的导出
+ DWG Viewer 程序化（前端或者后端）渲染浏览功能

#### 8. Paste.js

提供前端剪贴板直接上传附件 Blob 的功能。并且提供各种语言的后端 SDK。

完成后开发 WP 插件。

#### 9. WEB Printer

使用服务器伺服一个打印文件队列，然后通过 websocket 进行访问。

开发一个硬件打印机，只要连接到互联网，就会登录该设备，然后设备主动从设备的文件队列里面处理文件的打印。

提供 sdk 可以发送文件打印的请求。

#### 10. VPN Web debugger

可以通过 vpn 隧道，让服务器反向代理到开发的机器，实现开发机直接动态供互联网访问，直接在互联网上面调试。

#### 11. PyUnitRest

打造一个基于 Python unittest 的专门单元测试 RESTful 接口的框架。

#### 12. WP Reflector

制作一个基于采集和统计分析的 CMS 网站采集神器。

通过对特定网站的站内抓取，获取所有网页和资源，然后通过最长公共子串的方式提取特征，最终自动生成一套 WordPress 模板。

#### 13. Bloom Filter Set（低优先级）

制作一个 C 实现的持久化布隆过滤器的 Python 集合容器

#### 14. jquery.zipimg.js

实现前端的图片压缩功能，关键在于要用 jquery deferred 整合，不能够阻塞主循环并且能够给出进度提示。

提供 jpeg 和 png 两种压缩模式，估计需要从核心压缩算法开始处理。

##### Ref: 

<http://stackoverflow.com/q/17590136/2544762>
<https://gist.github.com/fish-ball/e30ca9d654cdcbebf86e>

<http://stackoverflow.com/q/32751867/2544762>