# 如何二次开发扩展功能
1. 创建路由 <br />
编辑router/menu.ts文件，仿照源码内容进行编写即可，国际化命名在src/i18n路径下
子级菜单项的icon表示首页会显示的图标，在[图标库](https://www.streamlinehq.com/icons/plump-duo-style?icon=ico_u2LnZo0gcR2eGaqG%3Fauth%3Dsign-up%3Fauth%3Dsign-up%3Fauth%3Dsign-up)中选取，放置在public/app路径下
<img width="1284" alt="image" src="https://github.com/user-attachments/assets/070fa251-fadf-426a-8c7f-be2eafee4216">
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/8e210a3a-a45a-4458-b7d9-434bfe9108e5">
2. 创建页面文件 <br />
在views文件夹下创建对应的文件夹和vue文件即可，脚本语言必须为typescript
<img width="406" alt="image" src="https://github.com/user-attachments/assets/834e74dc-cfc9-4e04-a023-254f441d2fb3">

