# 圈子 H5 项目 Vue3 + JS + Vite 重建产品文档

> 适用目标：根据当前 `circle-manage` 项目，重新生成一个 **Vue3 + JavaScript + Vite** 技术栈的新项目。  
> 文档用途：作为产品需求、页面清单、接口契约、状态设计、技术迁移与验收标准的统一说明。  
> 当前项目现状：Vue2 + Vue CLI + JS，包含前台话题社区 H5、客户端/微信登录、发帖、评论、个人中心、榜单、专题页，以及后台审核/话题配置页面。

## 1. 项目定位

本项目是长江云系 App / H5 场景下的“圈子/话题社区”业务模块。用户可以浏览话题、查看帖子、评论互动、发布图文/视频内容、关注用户、查看个人中心；审核人员可以在管理入口审核帖子、评论、文章内容，并维护话题配置。

新项目需要保持现有业务能力、路由、接口参数和多站点构建逻辑，同时升级为 Vue3 + JS + Vite。

## 2. 技术目标

### 2.1 新技术栈

建议使用：

| 类型 | 推荐方案 | 说明 |
| --- | --- | --- |
| 构建工具 | Vite | 替代 Vue CLI / Webpack |
| 框架 | Vue 3 | 保持 JavaScript，不强制 TypeScript |
| 组件写法 | Composition API + 少量 Options API 兼容 | 新模块优先 Composition API；迁移旧组件可临时保留 Options API |
| 路由 | vue-router 4 | 保持 hash 模式 |
| 状态管理 | Pinia | 替代 Vuex 3 |
| UI 组件 | Vant 4 + Element Plus | Vant 用于 H5；Element Plus 用于审核/配置类后台页面 |
| 请求库 | axios | 保留统一 request 封装 |
| 样式 | Less / CSS Modules 可选 | 保留 rem 适配和全局 reset |
| 轮播 | swiper/vue 新版 | 替代 vue-awesome-swiper |
| 拖拽 | vuedraggable@next 或 sortablejs 封装 | 替代 Vue2 版本 vuedraggable |
| Cookie | js-cookie | 保留 |
| 视频播放 | 优先确认 Vue3 版阿里云播放器组件；否则封装原生 AliPlayer | 当前 vue-aliplayer-v2 可能不兼容 Vue3 |
| 微信 JSSDK | weixin-js-sdk 或全局 wx | 保留签名接口和分享能力 |
| 地图 | 高德地图 JS API | 保留地点选择/搜索能力 |

### 2.2 工程目录建议

```text
src/
  api/
    circle.js
    topic.js
    member.js
    upload.js
    reward.js
    auth.js
  assets/
    css/
    images/
    font/
  components/
    common/
    community/
    media/
    login/
    map/
  composables/
    useClient.js
    useWechatShare.js
    useAuth.js
    useSite.js
    useAnonymous.js
    useNumberFormat.js
    useBackTop.js
    usePvStat.js
  router/
    index.js
    routes.js
  stores/
    app.js
    auth.js
    site.js
  utils/
    request.js
    rem.js
    mc.js
    oauth.js
    format.js
  views/
    admin/
    front/
    special/
```

## 3. 用户角色

| 角色 | 入口 | 能力 |
| --- | --- | --- |
| 普通游客 | H5 浏览器、微信、App 内嵌页 | 浏览首页、话题、帖子详情、搜索、专题、分享页 |
| 登录用户 | App 内、微信授权后、手机号登录后 | 发帖、评论、点赞、收藏、关注、个人中心、查看互动消息 |
| 内容作者 | 登录用户 | 编辑/删除自己的帖子，查看获赞/获评/粉丝/关注 |
| 审核人员 | 管理入口 | 审核帖子、评论、文章，查看审核数量 |
| 运营人员 | 管理入口 | 创建/编辑话题，配置话题样式、分享文案、榜单/Tab 设置 |

## 4. 运行环境

### 4.1 客户端环境

项目需要同时支持：

- App 内嵌 WebView
- 微信浏览器
- 普通手机浏览器
- 本地开发环境

### 4.2 多站点支持

当前项目通过域名识别站点，关键站点包括：

| 站点 | siteId | scheme | wap 域名 |
| --- | --- | --- | --- |
| 江汉风 | 10085 | jingzhou:// | wap.cjyunjianghanfeng.cn |
| 云上大冶 | 10102 | daye:// | m-dayeyun.cjyun.org |
| 云上蕲春 | 10126 | qichun:// | m-qichun.cjyun.org |
| 汉水襄阳 | 10125 | xiangyang:// | m-xiangyang.cjyun.org |
| 云上通城 | 10132 | tongcheng:// | m-tongcheng.cjyun.org |
| 测试站 | 10001 | changjiangyun:// | localhost |
| 长江云新闻 | 10008 | changjiangyun:// | m.hbtv.com.cn |
| 云上南漳 | 10115 | nanzhang:// | m-nanzhang.cjyun.org |
| 九头鸟FM | 10702 | jiutouniao:// | m-jiutouniao.cjyun.org |
| 10688测试站 | 10688 | changjiangyun:// | m-cloudappyszc.cjyun.org |
| 云上应城 | 10135 | yingcheng:// | m.ycrmtzx.cn |
| 云上咸安 | 10185 | xianan:// | wap.xarmt.cn |
| 云上崇阳 | 10133 | chongyang:// | m-yscy.cyxw.cn |
| 云上黄石 | 10200 | huangshi:// | app.hsgd.net.cn |
| 云上仙桃 | 10141 | xiantao:// | m.xiantaoapp.com |

### 4.3 Vite 环境变量

Vue CLI 的 `VUE_APP_*` 需要迁移为 Vite 的 `VITE_*`。

建议配置：

```env
VITE_SITE=default
VITE_ORIGIN=/huodong/circle-h5
VITE_ORIGIN_OUTTER=https://example.com/huodong/circle-h5
VITE_IMAGE_URL=https://img.cjyun.org.cn
VITE_API_BASE=/
VITE_PROXY_TARGET=http://m.cmstop.cjyun.test/
```

构建脚本建议：

```json
{
  "scripts": {
    "dev": "vite --host 0.0.0.0 --port 8080",
    "build": "vite build --mode production",
    "build:test": "vite build --mode testing",
    "build:xianan": "vite build --mode production_xianan",
    "build:test_xianan": "vite build --mode testing_xianan",
    "build:xiantao": "vite build --mode production_xiantao",
    "build:test_xiantao": "vite build --mode testing_xiantao",
    "preview": "vite preview --host 0.0.0.0"
  }
}
```

Vite 输出目录需保持现有规则：

| 站点 | 输出目录 |
| --- | --- |
| default | `circle-h5` |
| xianan | `circle-h5-xianan` |
| xiantao | `circle-h5-xiantao` |

## 5. 核心业务模块

### 5.1 首页

路由：`/index`

根据 `VITE_SITE` 切换页面：

| 站点 | 页面 |
| --- | --- |
| default | `Index` |
| xianan | `IndexXianan` |
| xiantao | `IndexXiantao` |

首页能力：

- 下拉刷新
- 顶部轮播图
- 公告/置顶内容轮播
- 推荐话题
- 热门话题
- 模块化活动/专题入口
- 帖子流列表
- 话题榜单/用户榜单
- 发帖入口
- 搜索入口
- 点赞、收藏、关注、跳转详情
- 客户端内打开原生内容页
- 微信分享配置

### 5.2 话题列表

路由：

- `/topiclist/`
- `/pure-topiclist?word=xxx`
- `/topic-search`
- `/report-taglist`

能力：

- 查看全部话题
- 搜索话题和帖子
- 查看推荐问政话题
- 从搜索结果进入话题详情或帖子详情
- 关注/取消关注话题或用户

### 5.3 话题详情

路由：`/topicdetails/:id`

能力：

- 展示话题头图、名称、简介、统计数据
- 展示话题下帖子列表
- 支持最新/最热 Tab
- 支持自定义 Tab 样式
- 关注话题
- 进入发帖页并带入 `tag_id`
- 配置微信分享
- 支持回到顶部
- 支持 PV 统计

### 5.4 帖子详情 / 分享详情

路由：

- `/sharedetail/:id`
- `/topic_edit/:id`

能力：

- 展示帖子图文、视频、轮播图片、投票、位置、标签、作者信息
- 图片预览
- 视频播放
- 评论列表
- 评论发布
- 点赞、收藏、分享
- 关注作者
- 匿名帖展示处理
- 打赏入口和打赏记录
- 作者编辑自己的帖子
- 审核/驳回相关状态展示

### 5.5 发帖

路由：`/take_post`

能力：

- 发布文字内容
- 选择话题
- 上传图片
- 上传视频
- 拖拽排序附件
- 图片压缩
- 选择地理位置
- 匿名发布
- 视频标签选择
- Android 上传兼容提示
- 登录校验
- App 唤醒/客户端发帖校验

### 5.6 个人中心

路由：`/usercenter/:id`

特殊参数：

- `mine`：当前登录用户
- 具体 id：其他用户主页

能力：

- 用户头像、昵称、认证标识、统计数据
- 我的帖子/收藏/评论等内容列表
- 关注、粉丝、获赞、获评入口
- 拉黑用户入口
- 编辑/删除自己的帖子
- 进入帖子详情
- 匿名内容处理

### 5.7 消息和互动列表

路由：

- `/notify`
- `/attentions`
- `/fans`
- `/collections`
- `/get_comments`
- `/get_praised`
- `/comments`
- `/blockuser`

能力：

- 通知列表
- 关注列表
- 粉丝列表
- 收藏列表
- 获评列表
- 获赞列表
- 评论列表
- 黑名单列表

### 5.8 专题页

路由：

- `/special/:id`
- `/content-list`

根据站点切换：

- `xiantao` 使用 `SpecialXiantao` 和 `ContentListXiantao`
- 其他站点使用默认页面

能力：

- 专题 Banner 轮播
- 内容分类列表
- 内容详情跳转
- 视频/图片内容展示
- 站点特定静态配置

### 5.9 审核管理

路由：

- `/`
- `/article`
- `/comment`
- `/topic`
- `/topic_set`
- `/topic_view`

能力：

- 管理首页查看审核数量
- 帖子审核列表
- 评论审核列表
- 文章审核列表
- 话题管理列表
- 创建/编辑话题
- 查看话题数据
- 驳回/下线理由选择
- 一级/二级审核开关

## 6. 路由清单

| 路径 | 名称 | 模块 | 说明 |
| --- | --- | --- | --- |
| `*` | Home | 管理 | 重定向到 `/` |
| `/` | Home | 管理 | 管理首页/审核入口 |
| `/article` | Article | 管理 | 文章审核 |
| `/comment` | Comment | 管理 | 评论审核 |
| `/topic` | Topic | 管理 | 话题管理 |
| `/topic_set` | Topic_Set | 管理 | 新增/编辑话题 |
| `/topic_view` | Topic_View | 管理 | 话题查看 |
| `/sharedetail/:id` | ShareDetail | 前台 | 帖子详情 |
| `/topiclist/` | TopicList | 前台 | 话题列表 |
| `/topicdetails/:id` | TopicDetails | 前台 | 话题详情 |
| `/topic-search` | TopicSearch | 前台 | 搜索 |
| `/pure-topiclist` | PureTopicList | 前台 | 纯话题搜索列表 |
| `/usercenter/:id` | UserCenter | 前台 | 用户中心 |
| `/attentions` | Attentions | 前台 | 关注列表 |
| `/collections` | Collections | 前台 | 收藏列表 |
| `/get_comments` | GetComments | 前台 | 获评列表 |
| `/get_praised` | GetPraised | 前台 | 获赞列表 |
| `/comments` | Comments | 前台 | 评论列表 |
| `/take_post` | TakePost | 前台 | 发帖 |
| `/index` | Index | 前台 | 首页，按站点切换 |
| `/notify` | Notify | 前台 | 通知 |
| `/fans` | Fans | 前台 | 粉丝 |
| `/blockuser` | BlockUser | 前台 | 黑名单 |
| `/topic_edit/:id` | TopicEdit | 前台 | 编辑帖子 |
| `/content-list` | ContentList | 前台/专题 | 内容列表，按站点切换 |
| `/special/:id` | Special | 前台/专题 | 专题详情，按站点切换 |
| `/report-taglist` | ReportTagList | 前台 | 问政推荐话题 |

新项目必须使用 `createWebHashHistory()`，保持 hash 路由，避免影响已有分享链接。

## 7. 全局状态设计

建议使用 Pinia，拆成 3 个 store。

### 7.1 app store

字段：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `isLoading` | Boolean | 全局请求 loading |
| `headerTitle` | String | 标题 |
| `pageon` | String | 当前页面标识 |
| `isAndroid` | Boolean | Android 环境 |
| `isClearTime` | Boolean | 时间选择器清空信号 |
| `isMobileLoginDialog` | Boolean | 手机号登录弹窗 |
| `startupDone` | Boolean | 首页启动图是否完成 |

### 7.2 auth store

字段：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `appUserPublicInfo` | Object | App 公共用户信息 |
| `appUserInfo` | Object | App 加密用户信息，用于接口签名 |
| `h5UserInfo` | Object | H5 登录用户信息 |
| `wxCode` | String | 微信 OAuth code |
| `openid` | String | 微信 openid |
| `waitOpenid` | String | 待绑定 openid |
| `accessToken` | String | 微信 access token |
| `isBindOpenid` | Boolean | 手机登录后是否绑定 openid |
| `isUpdateDataAfterLogin` | Boolean | 绑定后是否刷新数据 |

### 7.3 site store

字段：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `currentSite` | Object | 当前站点配置 |
| `auditLevel` | Number | 审核级别 |
| `auditSwitch` | String | 二级审核开关 |

## 8. 接口规范

### 8.1 请求封装

统一封装 `src/utils/request.js`：

- `baseURL` 默认为 `/`
- `timeout`：20000ms
- 开发环境保留 `/api` 前缀，由 Vite proxy 转发
- 生产环境移除 `/api/` 前缀，保持当前项目行为
- 请求开始设置 `isLoading = true`
- 响应/异常设置 `isLoading = false`
- POST 默认使用 `application/x-www-form-urlencoded;charset=UTF-8`
- 图片/视频上传使用 `multipart/form-data`
- 如果存在 App 用户签名信息，自动注入：

```js
{
  memberid: appUserInfo.userid,
  timestamp: appUserInfo.timestamp,
  sign: appUserInfo.signature,
  nonce: appUserInfo.nonce
}
```

### 8.2 API 清单

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| GET | `/api/circle/audit` | 审核数量 |
| GET | `/api/circle/topic` | 帖子审核相关 |
| POST | `/api/circle/topic` | 帖子审核操作 |
| GET | `/api/circle/reply` | 评论审核相关 |
| POST | `/api/circle/reply` | 评论审核操作 |
| GET | `/api/circle/tag` | 话题管理 |
| POST | `/api/circle/tag` | 话题创建/编辑/操作 |
| GET | `/api/circle/tagapi` | 前台话题相关 |
| POST | `/api/circle/tagapi` | 前台话题操作 |
| GET | `/api/circle/topicapi` | 前台帖子列表/详情 |
| POST | `/api/circle/topicapi` | 前台帖子操作 |
| POST | `/api/circle/diggapi` | 点赞 |
| GET | `/api/circle/replyapi` | 帖子评论 |
| POST | `/api/circle/replyapi` | 发布/操作评论 |
| GET | `/api/circle/commonapi` | 通用杂项 |
| POST | `/api/circle/commonapi` | 关注、分享、收藏等通用操作 |
| GET | `/api/circle/memberapi` | 用户相关 |
| POST | `/api/circle/memberapi` | 用户操作 |
| POST | `/api/circle/postingapi` | 发帖 |
| GET | `/api/circle/rankApi` | 榜单 |
| POST | `/api/index/upload/file?type=attachment&file=upload` | 图片上传 |
| GET | `/api/index/vms/getunique` | 获取 VMS 上传 key |
| POST | `/api/index/vms/upload` | 视频上传 |
| GET | `/api/ajax/user` | H5 登录状态 |
| POST | `/api/login/sendsmsNoCaptcha` | 发送短信验证码 |
| POST | `/api/login/cloud` | 手机验证码登录 |
| GET | `/api/ajax/wechatShare` | 微信分享签名 |
| GET | `/api/reward/switch` | 打赏配置 |
| GET | `/api/reward/contentlog` | 打赏记录 |
| GET | `/api/ajax/list` | 通用内容列表 |

### 8.3 action 参数约定

现有后端大量接口通过同一路径 + `action` 字段区分操作。重建时应保留该模式，不要自行拆分路径。建议在 API 层为每类 action 建立语义化函数。

示例：

```js
export function getTopicList(params) {
  return request.get('/api/circle/topicapi', { params })
}

export function postTopicAction(params) {
  return request.post('/api/circle/topicapi', qs.stringify(params))
}
```

## 9. 登录与授权

### 9.1 App 内登录

判断 `mc.isClient()`：

1. 调用 `mc.userGetInfo`
2. 如果已登录，保存公共用户信息
3. 调用 `mc.userGetEncryptInfo`
4. 保存加密签名信息
5. 后续接口自动带上 `memberid/timestamp/sign/nonce`
6. 如果未登录，调用 `mc.userLogin` 后再次获取用户信息

### 9.2 微信浏览器登录

判断 UA 是否为 MicroMessenger：

1. 优先读取 Cookie：`circle_openid_new`
2. 如果 URL 有 `code`，调用 `/api/circle/commonapi?action=wxuser`
3. 如果已绑定用户，保存 openid 和 H5 用户信息
4. 如果未绑定，打开手机号登录弹窗，并保存 `waitOpenid/accessToken`
5. 如果没有 code，跳转微信 OAuth

OAuth 跳转地址格式：

```text
https://open.weixin.qq.com/connect/oauth2/authorize
  ?appid=wx7ea456f17016fc22
  &redirect_uri={encoded jump_page url}
  &response_type=code
  &scope=snsapi_userinfo
  &state=STATE
  #wechat_redirect
```

### 9.3 普通浏览器登录

1. 调用 `/api/ajax/user`
2. 如果未登录，打开手机号登录弹窗
3. 发送验证码：`/api/login/sendsmsNoCaptcha`
4. 验证码登录：`/api/login/cloud`
5. 登录后保存 `h5UserInfo`

### 9.4 手机登录弹窗

能力：

- 手机号输入
- 短信验证码输入
- 验证码倒计时
- 登录按钮 loading
- 绑定微信 openid
- 登录成功刷新当前数据

## 10. 客户端能力

现有 `mc.js` 是 App bridge 的核心依赖。新项目必须保留以下能力封装：

| 能力 | 用途 |
| --- | --- |
| `mc.isClient()` | 判断是否 App 内 |
| `mc.pushLinkViewController(url, title)` | App 内打开 H5 链接 |
| `mc.openContentView(payload)` | 打开原生内容详情 |
| `mc.userGetInfo(callback)` | 获取用户基础信息 |
| `mc.userGetEncryptInfo(callback)` | 获取加密签名信息 |
| `mc.userLogin(callback)` | 唤起 App 登录 |

非 App 环境下，涉及必须在客户端操作的功能，需要展示提示并尝试通过 scheme 唤醒 App。

## 11. 微信分享

### 11.1 签名

进入需要分享的页面后调用：

```js
GET /api/ajax/wechatShare?url={encodeURIComponent(location.href)}
```

成功后调用：

- `wx.config`
- `wx.ready`
- `wx.onMenuShareTimeline`
- `wx.onMenuShareAppMessage`
- `wx.onMenuShareQQ`
- `wx.onMenuShareWeibo`
- `wx.onMenuShareQZone`

### 11.2 默认分享图

默认分享图：

```text
https://img.cjyun.org.cn/a/10688/202305/1cdf78362097cf32a32c330193e3ad91.png
```

### 11.3 分享字段

| 字段 | 说明 |
| --- | --- |
| `title` | 分享标题 |
| `desc` | 分享描述 |
| `link` | 分享链接 |
| `imgUrl` | 分享图标 |

## 12. 通用业务规则

### 12.1 匿名规则

当帖子 `anonymous == '1'`：

- 作者本人可看到真实头像和昵称
- 非作者看到匿名头像和“匿名用户”
- 认证 V 标识对非作者隐藏

作者判断：

```js
h5UserInfo.memberid === id || appUserInfo.userid === id
```

### 12.2 数字格式

| 规则 | 展示 |
| --- | --- |
| 空值 | `0` 或空字符串，根据场景 |
| 大于等于 10000 | `(value / 10000).toFixed(1) + 'w+'` |
| 角标数字大于等于 10 | `9+` |

### 12.3 时间格式

帖子/评论时间展示：

- 1 分钟内：刚刚
- 1-60 分钟：x分钟前
- 1-24 小时：x小时前
- 1-7 天：x天前
- 更早：`YYYY-MM-DD`

### 12.4 图片取值

缩略图兼容以下结构：

```js
image.thumb.url
image.thumbs.url
image.thumb[0].url
image.thumbs[0].url
```

## 13. UI 与交互要求

### 13.1 H5 页面

- 以移动端为主
- 使用 rem 适配
- 保留当前视觉资源和图标
- 列表页支持空状态、loading、加载更多
- 弹窗、ActionSheet、Toast 使用 Vant 4
- 图片使用懒加载
- 视频区域需有加载、错误和封面状态
- 所有按钮点击需防重复提交

### 13.2 管理页面

- 可继续保持移动 H5 风格，也可使用 Element Plus
- 表单字段、搜索、审核操作必须清晰
- 审核弹窗必须保留驳回/下线理由
- 话题配置必须支持已有字段，不得丢失旧配置

### 13.3 兼容样式迁移

Vue2 的 `/deep/` 需要迁移为：

```css
::v-deep(.van-icon-contact) {
  /* styles */
}
```

Vue2 的 `.sync` 和部分组件 `v-model` 需要迁移为 Vue3 语法：

```vue
<van-popup v-model:show="show" />
```

## 14. 组件清单

| 组件 | 说明 | Vue3 重建建议 |
| --- | --- | --- |
| `Header` | 话题/用户/页面头部 | 拆分为 `AppHeader`、`UserHeader`、`TopicHeader` |
| `topicListStyleOne` | 帖子列表样式一 | 重构为 `TopicCardList` + `TopicCard` |
| `topicListStyleTwo` | 帖子列表样式二 | 统一卡片组件，通过 prop 切换布局 |
| `ArticleDetail` | 审核文章/帖子详情 | 和前台详情共用媒体展示组件 |
| `Reward` | 打赏 | 独立 composable 拉取配置和记录 |
| `ListPlayer` | 视频播放器 | 封装 Vue3 播放器适配层 |
| `Rank` | 榜单 | 拆分榜单列表和日期选择 |
| `TopicDetailTop` | 话题详情头部 | 保留独立组件 |
| `MobileLogin` | 手机号登录 | 改为 Vant 4 Dialog/Popup |
| `timePicker` | 时间选择器 | 改为 Vant 4 Picker/DatePicker |
| `Map` | 地图选择 | 封装高德地图初始化和销毁 |
| `MapSearch` | 地点搜索 | 封装 PlaceSearch |
| `Login` | 管理登录 | 评估是否仍需保留 |
| `CommentDetail` | 评论详情 | 作为详情子组件 |
| `Vote` | 投票展示 | 独立投票组件 |
| `Loading` | 全局加载 | 可用 Vant Loading 或保留自定义 |

## 15. 迁移实现建议

### 15.1 第一阶段：项目骨架

1. 使用 Vite 创建 Vue3 + JS 项目
2. 安装依赖：

```bash
npm install vue@latest vue-router@latest pinia axios qs js-cookie vant@latest element-plus less swiper
```

3. 配置 Vite：

- `base: './'`
- `server.proxy['/api']`
- 多 mode 输出目录
- alias `@ -> src`

4. 建立路由、store、request、rem、reset、assets。

### 15.2 第二阶段：基础能力迁移

优先迁移：

- `request.js`
- `mc.js`
- `oauth.js`
- `useSite`
- `useAuth`
- `useClient`
- `useWechatShare`
- `useAnonymous`
- `useNumberFormat`
- `usePvStat`
- `useBackTop`

### 15.3 第三阶段：页面迁移顺序

建议顺序：

1. 管理首页 `/`
2. 审核页 `/article`、`/comment`
3. 话题管理 `/topic`、`/topic_set`、`/topic_view`
4. 前台首页 `/index`
5. 话题列表和搜索
6. 话题详情
7. 帖子详情
8. 发帖
9. 个人中心
10. 互动列表
11. 专题页

原因：先迁移管理页可快速验证接口、request、store；再迁移前台主链路。

### 15.4 第四阶段：替换不兼容依赖

| 旧依赖 | 新方案 |
| --- | --- |
| `vue@2` | `vue@3` |
| `vue-router@3` | `vue-router@4` |
| `vuex@3` | `pinia` |
| `vant@2` | `vant@4` |
| `element-ui` | `element-plus` |
| `vue-awesome-swiper` + `swiper@3` | `swiper/vue` |
| `vuedraggable@2` | `vuedraggable@next` 或 SortableJS |
| `vue-aliplayer-v2` | Vue3 兼容组件或原生 AliPlayer 封装 |
| Vue filters | 普通函数 / computed |
| `Vue.prototype` | `app.config.globalProperties` 或 composables |
| `$bus` | mitt 或 Pinia 事件状态 |

## 16. 验收标准

### 16.1 构建验收

- `npm run dev` 可启动
- `npm run build` 成功输出 `circle-h5`
- `npm run build:xianan` 成功输出 `circle-h5-xianan`
- `npm run build:xiantao` 成功输出 `circle-h5-xiantao`
- 生产构建无 source map 或按现有策略关闭
- 静态资源路径在子目录部署下可正常加载

### 16.2 功能验收

必须通过以下主流程：

- 游客打开 `/index` 能看到首页数据
- 搜索话题并进入话题详情
- 进入帖子详情，图片预览正常
- 视频帖子可以播放
- 登录后可以点赞、收藏、关注
- 登录后可以发表评论
- 登录后可以发图文帖
- 登录后可以发视频帖
- App 内自动获取用户签名，接口带签名参数
- 微信内授权后能绑定/识别用户
- 微信分享标题、描述、图片正确
- 个人中心能查看本人和他人主页
- 编辑自己的帖子可用
- 收藏、评论、获赞、粉丝、关注列表可用
- 管理端帖子/评论/文章审核可用
- 话题创建、编辑、查看可用
- 仙桃、咸安站点首页和专题页展示正确

### 16.3 兼容验收

测试环境：

- iOS Safari
- Android Chrome
- 微信 iOS
- 微信 Android
- App iOS WebView
- App Android WebView

重点验证：

- rem 布局
- 顶部安全区
- Android 上传
- scheme 唤醒 App
- 微信 OAuth 回跳
- 高德地图定位/搜索
- 视频全屏
- 图片预览
- 软键盘弹起后的评论输入框

## 17. 主要风险点

| 风险 | 等级 | 说明 | 应对 |
| --- | --- | --- | --- |
| Vant 2 到 Vant 4 API 差异 | 高 | `v-model`、Dialog、ActionSheet、Picker 写法变化 | 逐页迁移并建立组件适配层 |
| Element UI 不兼容 Vue3 | 中 | 需要换 Element Plus | 管理页集中改造 |
| Swiper 版本跨度大 | 高 | 当前依赖 `swiper@3` | 使用新版 `swiper/vue` 重写轮播配置 |
| 阿里云播放器组件兼容性 | 高 | `vue-aliplayer-v2` 可能不可用 | 优先做播放器适配组件 |
| App bridge 行为不可本地完全验证 | 高 | 依赖真实客户端 | 准备 mock bridge 和真机回归 |
| 微信 OAuth/分享 | 高 | 依赖域名、签名、公众号配置 | 用测试域名和真机微信验证 |
| 大组件迁移容易引入回归 | 中高 | 多个 1000+ 行页面 | 先平移，再拆分 |
| 生产路径变化 | 中 | Vite 静态资源路径和 Vue CLI 不同 | 保持 `base: './'`，构建后部署验证 |
| 直接修改 store state 的旧习惯 | 中 | Pinia 下应规范 action | API 层和组件中统一写法 |

## 18. 推荐最小可交付版本

第一版 Vue3 新项目建议覆盖：

1. 项目骨架、路由、store、request
2. 首页 `/index`
3. 话题列表 `/topiclist`
4. 话题详情 `/topicdetails/:id`
5. 帖子详情 `/sharedetail/:id`
6. 登录弹窗
7. 点赞/收藏/评论
8. 发帖基础图文能力
9. 微信分享
10. 默认站点构建

第二版补齐：

1. 视频上传/播放
2. 地图
3. 个人中心完整链路
4. 互动列表
5. 咸安/仙桃定制页
6. 管理审核页

第三版优化：

1. 大组件拆分
2. 统一卡片组件
3. 接口 action 函数语义化
4. 错误兜底和埋点
5. 自动化测试和真机测试清单

## 19. 生成新项目时的提示词建议

可以把下面内容作为生成新 Vue3 项目的提示词：

```text
请基于 Vue3 + JavaScript + Vite 创建一个移动端 H5 项目，业务为“圈子/话题社区”。请使用 vue-router 4 hash 模式、Pinia、axios、Vant 4、Element Plus、Less、swiper/vue、js-cookie。项目需要保留以下路由：/、/article、/comment、/topic、/topic_set、/topic_view、/index、/topiclist、/topicdetails/:id、/sharedetail/:id、/take_post、/usercenter/:id、/topic-search、/pure-topiclist、/notify、/attentions、/fans、/collections、/get_comments、/get_praised、/comments、/blockuser、/topic_edit/:id、/content-list、/special/:id、/report-taglist。

请实现统一 request 封装：开发环境 /api 代理，生产环境移除 /api 前缀；请求自动 loading；POST 使用 qs.stringify；如果 auth store 中存在 appUserInfo.userid/timestamp/signature/nonce，自动注入 memberid/timestamp/sign/nonce。

请实现 useClient、useAuth、useSite、useWechatShare、useAnonymous、useNumberFormat、useBackTop、usePvStat 等 composables，并按文档中的页面能力拆分组件。项目必须支持 default、xianan、xiantao 三种站点构建，输出目录分别为 circle-h5、circle-h5-xianan、circle-h5-xiantao。
```

## 20. 附录：旧项目到新项目映射

| 旧文件 | 新位置建议 |
| --- | --- |
| `src/utils/api.js` | `src/utils/request.js` |
| `src/api/post.js` | `src/api/circle.js` 等拆分文件 |
| `src/store/index.js` | `src/stores/app.js`、`auth.js`、`site.js` |
| `src/router/index.js` | `src/router/routes.js` + `src/router/index.js` |
| `src/utils/common.js` | `src/composables/useAnonymous.js`、`useNumberFormat.js`、`useNavigation.js` |
| `src/utils/clientConfig.js` | `src/composables/useClient.js`、`useSite.js`、`useAuth.js` |
| `src/utils/wxconfig.js` | `src/composables/useWechatShare.js` |
| `src/utils/backTop.js` | `src/composables/useBackTop.js` |
| `src/utils/pvStat.js` | `src/composables/usePvStat.js` |
| `src/viewsfront/*` | `src/views/front/*` |
| `src/views/*` | `src/views/admin/*` |
| `src/components/loading` | `src/components/common/AppLoading.vue` |

