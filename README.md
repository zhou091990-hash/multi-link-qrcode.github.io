# 多链接聚合二维码生成器
静态前端项目，无需后端，一键生成包含多个网址的聚合二维码。
扫码后进入选择页面，点击对应名称跳转不同网址。

## 功能
1. 自定义多条链接名称与网址
2. 本地浏览器存储数据，刷新不丢失
3. 实时生成聚合二维码
4. 支持下载二维码PNG图片
5. 响应式，手机/电脑完美适配
6. 可部署 GitHub Pages 免费在线使用

## 使用方法
1. 克隆/下载本仓库代码
2. 打开 index.html 添加链接
3. 自动生成二维码，点击下载保存
4. 他人扫码打开 redirect.html 选择链接访问

## 部署 GitHub Pages
1. 将全部文件上传至 GitHub 仓库
2. 仓库设置 → Pages
3. Source 选择 `Deploy from a branch`
4. Branch 选择 main / root 文件夹，保存
5. 等待1分钟，获得在线访问地址

## 技术栈
原生 HTML + CSS + JavaScript
QRCode.js 二维码生成库
LocalStorage 本地数据持久化
无后端、无数据库、纯静态