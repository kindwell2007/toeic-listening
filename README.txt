TOEIC 听力学习 PWA（Lesson 1–7）

本目录是可安装的静态网页应用。Lesson 1 沿用原模板内容；Lesson 2–7 根据 txt 转录稿整理为英文与中文对照。点击英文句子可显示或隐藏中文。应用会缓存页面和课程数据，首次打开需要联网。

通过 Firebase Hosting + GitHub 部署 HTTPS

1. 在 Firebase Console 创建或选择一个 Firebase 项目，并创建一个 GitHub 仓库。
2. 将本目录中的文件提交并推送到 GitHub 仓库。
3. 在本目录打开终端，安装并登录 Firebase CLI：
   npm install -g firebase-tools
   firebase login
4. 连接 Hosting 项目并生成 GitHub Actions 部署流程：
   firebase use --add
   firebase init hosting:github
   按提示选择刚才的 Firebase 项目和 GitHub 仓库。
5. 按 Firebase CLI 提示提交生成的工作流文件。之后推送到主分支即可部署。

firebase.json 已将当前目录设为静态站点根目录。Firebase Hosting 会提供 HTTPS 地址（通常为 https://<项目ID>.web.app）。相关的 GitHub 部署流程和密钥需要由 Firebase CLI 根据你的 Google 与 GitHub 账户生成；本目录不包含账户凭据。

在 Pixel 7a 安装

1. 用手机 Chrome 打开部署后的 HTTPS 地址。
2. 选择页面上的“安装”按钮，或 Chrome 菜单中的“安装应用 / 添加到主屏幕”。
3. 首次打开后，页面和课程文本会加入离线缓存；之后可从主屏幕以独立应用窗口启动。

课程文本说明

Lesson 2–7 使用所提供的 txt 转录稿整理，中文是离线机器翻译参考。已对各课音频抽听片段并修正可确认的重复示例与题目分段；未逐句人工校对完整录音，转录稿中的个别词句仍可能有误。