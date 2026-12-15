# 基于微信小程序的二手交易平台的设计与实现

**项目编号** `A-254`  
**技术栈** 见项目说明

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-254，基于微信小程序的二手交易平台的设计与实现」。具体材料以回复为准。

## 项目简介

随着电商零售信息化建设的推进，商家对业务办理的规范性、数据留痕的完整性以及查询统计的实时性提出了更高要求。在二手交易平台这类场景中，业务通常横跨业务数据、用户、统计等多个环节，参与者既有消费者，也有移动端用户。

为管理员提供基础数据等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　首页物品推荐、分类浏览、商品详情、图片上传发布、收藏与取消、我的发布管理。

在部署上只依赖 Python 运行环境与 MySQL，不引入 Redis、消息队列等中间件，保证在单机上可完整运行。

#### 核心功能

**系统特点**

- **单端集中**　微信小程序端，所有功能在同一入口内完成，交互路径短。
- **角色划分**　admin / user，权限通过登录态与角色字段控制。
- **数据规模**　0 张业务表、0 个接口、0 个功能模块，表与表之间通过主外键与业务字段关联。
- **技术要点**　小程序本地缓存登录态。
- **轻依赖部署**　仅需运行环境 + MySQL，导入 SQL 即可启动，无第三方服务依赖。

本系统以页面浏览为主，用例集中在页面跳转与内容展示，详见第 5 章。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **配色**　主色统一，状态用色区分（成功绿 / 警告橙 / 危险红），避免大面积高饱和色。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

本系统是微信小程序，业务逻辑分布在页面（Page）与云函数两端，没有自建 Web 服务。因此本章按「全局配置 → 页面实现 → 云函数」的顺序说明。系统共 13 个页面，其中 4 个是 tabBar 主页面，共引用 1 个云函数、1 个数据库集合。

JS 在 data 中维护页面状态，onLoad 拉数据、onPullDownRefresh 下拉刷新、按钮事件通过 setData 更新视图。

约定 code=200 表示成功，非 200 时 message 携带可直接展示给用户的错误文案。分页数据统一放在 data.records（或 data.list）+ data.total 中，前端表格组件直接消费。

**安全设计**

- **认证机制**　通过会话或本地状态控制访问，关键操作在服务端二次校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。
- **连接池**　数据库连接由框架连接池统一管理（PDO 单例），避免每次请求新建连接。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。小程序端调用 wx.cloud.callFunction 进入云函数，由云函数访问云数据库并返回结果，客户端不直接持有数据库写权限。

本系统前端为静态页面，未使用前端框架，页面之间通过超链接跳转，数据由后端模板或接口直接渲染。

## 界面截图

[![二手交易首页](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-254/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-254/01.jpg)
[![商品分类](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-254/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-254/02.jpg)

[![商品详情](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-254/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-254/03.jpg)
[![发布闲置物品](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-254/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-254/04.jpg)

[![个人中心](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-254/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-254/05.jpg)
[![订单管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-254/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-254/06.jpg)

[![我的商品](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-254/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-254/07.jpg)
[![收藏清单](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-254/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-254/08.jpg)

[![校园用户](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-254/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-254/09.jpg)
[![实名认证表单](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-254/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/ed694508865b838bfac25f6ee1eaf2b9c4e8847f/assets/project-details/a-254/10.jpg)

图片来自本地运行截图（演示数据，浏览器兼容环境）。

### 功能要点

- 首页物品推荐、分类浏览、商品详情、图片上传发布、收藏与取消、我的发布管理

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
