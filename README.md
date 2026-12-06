<p align="center">
  <img src="assets/alpha-fde-logo.jpeg" width="72" height="72" alt="AlphaFDE" />
</p>

<h1 align="center">Alpha-Nexus</h1>

<p align="center">
  本地优先、AI 原生的社媒多账号矩阵、趋势雷达与受控发布工作台
</p>

<p align="center">
  简体中文 · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a>
</p>

<p align="center">
  <img alt="License" src="https://img.shields.io/static/v1?label=license&message=Closed--Source&labelColor=333333&color=666666" />
  <img alt="Architecture" src="https://img.shields.io/static/v1?label=architecture&message=Local--First&labelColor=333333&color=666666" />
  <img alt="Org" src="https://img.shields.io/static/v1?label=org&message=AlphaFDE&labelColor=333333&color=666666" />
</p>

---

> **闭源商业产品说明**：本仓库为 **Alpha-Nexus** 闭源商业产品的公开展示与技术说明页，核心源码由 [AlphaFDE（阿尔法前沿部署服务）](https://github.com/Alpha-FDE) 私有维护，本仓库不包含业务源代码。

![Alpha-Nexus 产品控制台界面](assets/preview.png)

## 核心能力与安全边界

- **本地优先架构**：业务数据库（SQLite）、素材索引与账号运行时全部留存本机，无云后台与多租户数据托管。
- **EgoLite 空间隔离**：每个账号与任务运行在独立隔离的 EgoLite 浏览器空间中，登录态与 Cookie 不导出、不离开本机设备。
- **23 项平台目录与分档执行**：内置创作后台、出海社媒与视频平台目录；除自定义占位外均支持显式 Dry-Run 契约校验。
- **人工接管与受控审批**：登录、2FA 校验与创作后台发布默认停留在人工接管页；高敏提交需绑定冻结单目标计划与单次审批。
- **趋势雷达与内容资产库**：支持行业赛道关键词采集、多语种物料切片管理与本地可复用内容库沉淀。

## 官网与合作

- 产品矩阵：[alphafde.cn/products](https://alphafde.cn/products)
- 方案咨询：[alphafde.cn](https://alphafde.cn)
- 组织主页：[github.com/Alpha-FDE](https://github.com/Alpha-FDE)
