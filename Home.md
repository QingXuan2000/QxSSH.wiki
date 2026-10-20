# QxSSH Wiki

> 自托管的 SSH 管理控制台：桌面式 Web UI、多主机与跳板链、终端 / 文件 / 转发 / 审计，以及可安装的第三方应用。

---

欢迎使用 QxSSH。本 Wiki 覆盖从**安装使用**到**第三方应用（插件）开发**的全部内容。

## 快速导航

**开始使用**

- [快速开始](Getting-Started) — 构建、运行、第一次登录
- [配置与命令行](Configuration) — 参数、环境变量、数据目录
- [安全模型](Security) — 鉴权、加密、主机密钥校验

**功能指南**

- [主机与跳板](Hosts-and-Jumps)
- [终端与命令执行](Terminal-and-Exec)
- [文件与 SFTP](Files-and-SFTP)
- [端口转发与内网 Web 代理](Tunnels-and-WebProxy)
- [sudo 提权与定时任务](Sudo-and-Schedules)
- [审计日志](Audit-Log)
- [权限系统](Permissions)
- [内置应用](Built-in-Apps)

**参考**

- [HTTP / WebSocket API](HTTP-API)
- [架构与代码结构](Architecture)
- [参与开发](Development)
- [排错与常见问题](Troubleshooting-and-FAQ)

**第三方应用开发**

- [应用开发总览](App-Development) — 从这里开始
- [manifest.json 参考](App-Manifest)
- [SDK：宿主桥](SDK-Host-Bridge)
- [SDK：系统 API 封装](SDK-Core-API)
- [SDK：执行与网络工具](SDK-Toolkit)
- [SDK：组件库与国际化](SDK-UI-and-I18n)
- [打包、安装与发布](App-Packaging)

## 这是什么

QxSSH 是一个用 Go 编写的**单二进制** Web 应用。它把一台机器变成管理所有 SSH 主机的门户：浏览器打开即是一个“桌面”，主机、终端、文件、转发、审计等都以**应用（App）**的形式运行在这个桌面上。所有凭据本地加密存储，所有操作留痕。

## 亮点

- 主机管理、跳板链（最多 5 级）、连接池与保活
- Web 终端（WebSocket + xterm.js）
- 命令执行与后台任务
- SFTP 文件管理
- 端口转发（local / remote / SOCKS5）与内网 Web 反向代理
- 审计日志（可加密记录请求体/头、轮转、归档、保留策略）
- 细粒度应用权限、应用私有存储与加密机密
- 中英双语、可安装第三方应用
