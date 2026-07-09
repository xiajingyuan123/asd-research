# 好友拜访 · ASD 社交互动影游 Demo

## 启动

直接双击 `index.html` 即可，不需要启动本地服务端。

首次进入会要求填写：

- API Key：选填；留空进入本地演示模式。
- Base URL：默认 `https://api.deepseek.com`。
- Model：默认 `deepseek-v4-flash`。

填写 API Key 后，页面会直接请求所配置服务的 `/chat/completions` 接口；未填写时使用内置规则完成全部剧情与评分。配置只保存在当前页面内存中，刷新或关闭页面后会清除。

> 纯浏览器直连要求接口服务允许浏览器跨域请求（CORS）。API Key 会由浏览器直接发送至所配置的 Base URL，请仅在可信设备和可信接口上使用。
>
> 本项目用于社交情境练习，不替代专业诊断或治疗建议。
