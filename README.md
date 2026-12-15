# 基于Python+PHP+微信小程序的农产品在线销售与微信小程序管理系统

**项目编号** `A-044`  
**技术栈** Python

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-044，基于Python+PHP+微信小程序的农产品在线销售与微信小程序管理系统」。具体材料以回复为准。

## 项目简介

为管理员提供会员、订单、商品、用户、分类、支付等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　分类浏览商品、商品详情与库存、购物车下单、订单状态流转、收货地址管理、会员与用户管理。

后端由 LeaderController、MemberController 承载，对应前端页面 1 个。

#### 适用角色

- **管理员**　系统最高权限，负责全局监管、用户管理、数据维护、统计分析。
- **普通用户**　注册登录后使用系统的核心业务功能。

#### 核心功能

**系统特点**

- **角色划分**　admin / user，权限通过用户表的角色字段控制。
- **数据规模**　15 张业务表、185 个接口、48 个功能模块，表与表之间通过主外键与业务字段关联。

本系统未使用前端框架，界面由静态页面组成，页面之间通过超链接跳转，见本章第三节。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **配色**　主色统一，状态用色区分（成功绿 / 警告橙 / 危险红），避免大面积高饱和色。
- **表单**　必填项标星，失去焦点即校验，错误信息就近显示。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

其余 143 个接口的路径与处理方法命名规律相同，可在 路由文件 中检索。

约定 code=200 表示成功，非 200 时 message 携带可直接展示给用户的错误文案。分页数据统一放在 data.records（或 data.list）+ data.total 中，前端表格组件直接消费。

所有页面通过 utils/request 统一发起请求：请求前注入 token，响应中 code != 200 时统一 wx.showToast，code == 401 时清除本地登录态并跳转登录页。页面只关心业务数据，不重复处理鉴权。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **索引**　主键与常用查询字段（如 address、category、collection）建立索引，15 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。
- **连接池**　数据库连接由框架连接池统一管理（PDO 单例），避免每次请求新建连接。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。登录态校验通过装饰器注入到每个接口函数上。

## 界面截图

[![演示视频 00:06](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-044/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-044/01.jpg)
[![演示视频 00:13](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-044/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-044/02.jpg)

[![演示视频 00:26](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-044/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-044/03.jpg)
[![演示视频 00:40](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-044/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-044/04.jpg)

[![演示视频 01:00](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-044/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-044/05.jpg)
[![演示视频 01:06](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-044/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-044/06.jpg)

[![演示视频 01:13](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-044/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-044/07.jpg)
[![演示视频 01:33](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-044/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-044/08.jpg)

[![演示视频 01:40](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-044/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-044/09.jpg)

图片来自演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-044」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
