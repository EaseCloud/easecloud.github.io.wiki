佛山市逸云计算机科技有限公司
-------------------------

逸云科技成立于2014年3月12日，目前主营方向是计算机软件及互联网开发，以及 CAD 工业制图自动化。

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