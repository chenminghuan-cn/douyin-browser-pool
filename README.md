<p align="center">
  <img src="assets/icon.svg" alt="抖音自动化" width="96">
</p>

# 抖音自动化 · 浏览器池

给爬虫和自动化脚本用的多开 Chrome 管理器。每个实例是一个独立的 Chrome profile，扫码登录一次，之后一直是登录状态。

做抖音相关的数据采集时，最麻烦的不是写抓取逻辑，而是登录态：多个账号要隔离，cookie 会过期，每次重新扫码又很烦。浏览器池把这件事单独拎出来管：实例开着的时候脚本可以直接连上去用，不用了就关掉释放内存，但登录票据留在磁盘上，下次打开还是登录状态。

这个仓库只放介绍，代码不公开。

## 能做什么

网页上的操作很简单：填一个实例名，点“新建并打开”，弹出的 Chrome 窗口里扫码登录，关窗口就是关闭实例。每个实例可以复制它的 Cookie 头、完整 cookie JSON，或者 CDP 连接地址。

脚本有两种接法：

- **直接拿票据**：调接口导出某个域名下的 cookie，塞进 HTTP 请求头
- **连到现有浏览器**：用 Playwright 通过 CDP 连上已经开着的那个 Chrome。登录态和窗口都是同一个，省掉了扫码

另外还提供实例的增删、启停接口，以及一个自检接口，可以检查 Chrome 在不在、显示环境行不行、数据目录能不能写，也能跑一遍“真启动、取票据、关闭”的端到端验证。

## 怎么搭的

一个 Node 服务管理一组 Chrome 进程，每个实例一个独立的 user-data-dir，登录票据就存在里面。想备份某个账号的登录态，把对应的目录整个拷走就行。

服务重启后，会按记录重新接管还在运行的浏览器，不会出现孤儿进程。

它必须跑在装了 Chrome 的机器上。平台上也注册了这个应用，但 serverless 函数里既没有浏览器也没有持久磁盘，所以线上那份只有界面，会直接提示“起不了浏览器”。要上云，需要放进 [pi-cloud](https://github.com/chenminghuan-cn/pi-cloud) 的沙箱里跑，那里自带 Chrome 和云盘。浏览器跑在 Kubernetes Pod 里、应用只做调度台的方案已经设计好了，还没有实施。

## 技术栈

Node.js、Chrome DevTools Protocol、Playwright、React、Ant Design、esbuild。

## 和 OpsPanda 的区别

[OpsPanda](https://github.com/chenminghuan-cn/opspanda) 把账号托管在云电脑上，每台机器上有常驻的探针负责采集和执行，还有团队、权限这一整套。浏览器池要轻得多：在本机多开 Chrome，只负责把登录态留住，给别的脚本复用，没有探针，也没有团队协作。

## 关于源码

闭源，不提供代码。想交流的话，可以通过 GitHub 主页找我。

---

Copyright © 2026 chenminghuan-cn. All rights reserved. 详见 [LICENSE](LICENSE)。
