# 如何二次开发扩展功能
1. 创建路由，仿照源码内容进行编写即可
<img width="1284" alt="image" src="https://github.com/user-attachments/assets/070fa251-fadf-426a-8c7f-be2eafee4216">

* 图标、名称、跳转等信息要在router/menu.ts文件更新（看下图），国际化命名在src/i18n路径下仿写即可，父级图标使用element-plus的图标库，名称一样即可，子集图标主要体现在首页导航处[图标库](https://www.streamlinehq.com/icons/plump-duo-style?icon=ico_u2LnZo0gcR2eGaqG%3Fauth%3Dsign-up%3Fauth%3Dsign-up%3Fauth%3Dsign-up)中选取蓝色接近的，放置在public路径下
<img width="895" alt="image" src="https://github.com/qiwentaidi/Slack/assets/104491549/803b4177-594b-4f3b-a4ba-b7d68f5a2303">
<img width="355" alt="image" src="https://github.com/qiwentaidi/Slack/assets/104491549/d8899893-89ec-4ba3-b0ea-9dd4125adb6f">
* 增加完成后就会在侧边栏出现新的路由
<img width="694" alt="image" src="https://github.com/qiwentaidi/Slack/assets/104491549/0799c1a7-5638-48c6-80f8-3ddc3bab0610">


