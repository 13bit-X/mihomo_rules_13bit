# 免费、低频大陆拨测

## Globalping

官方资料：
- [API 规范](https://github.com/jsdelivr/globalping/blob/master/public/v1/spec.yaml)
- [请求与响应参数](https://github.com/jsdelivr/globalping/blob/master/public/v1/components/schemas.yaml)
- [免费额度](https://globalping.io/credits)

截至 2026-10-26，匿名无需密钥，每小时 250 次免费探测，每个节点计一次；单任务最多 50 个节点。实际使用前核对当前额度与节点覆盖，不把这些数值视为永久承诺。低频检测通常选择约 6～9 个不同地区和运营商的节点即可；不为凑数量选择重复或无关节点。

1. `GET https://api.globalping.io/v1/probes` 获取实时节点。筛选 `location.country == "CN"`，按 `location.city`、`location.asn`、`location.network` 选择。`eyeball-network` 表示接入网标签，不保证等同于用户的家庭宽带；`datacenter-network` 为机房标签。是否存在石家庄节点以实时列表为准。
2. `POST https://api.globalping.io/v1/measurements` 创建任务。示例中的南京电信节点仅在当前列表仍存在时使用：

```json
{
  "type": "http",
  "target": "registry.npmjs.org",
  "locations": [{"country": "CN", "city": "Nanjing", "asn": 4134}],
  "limit": 1,
  "measurementOptions": {
    "protocol": "HTTPS",
    "request": {"method": "GET", "path": "/is-number/latest"}
  }
}
```

3. 使用返回的 `id` 调用 `GET /v1/measurements/{id}`，等待任务结束。遵守服务端限流与官方轮询建议，合理设置超时，失败后不要无限重试。需要严格比较相同探针时，后续任务可用首次任务的 `id` 作为 `locations`（以官方规范为准）。
4. 逐节点读取 `probe` 元数据及 `result.statusCode`、`headers`、`timings`、`tls.authorized`、错误信息；必要时检查 `rawBody`，如包信息中的名称和版本。API 请求成功或任务 `finished` 不代表目标可用。输出仅保留必要摘要，避免整段网页正文、二进制包内容或 Cookie。

探针 DNS 配置可能不同于运营商默认 DNS，地区/ASN 及网络标签也不能保证路径完全代表当地所有用户。结果异常时再补充 DNS 检测、海外对照或另一家平台，不需要每次机械执行全部检测。

## npm 案例的可复用判断

分别测试 `www.npmjs.com/`、`registry.npmjs.org/is-number/latest`，以及元数据 `dist.tarball` 指向的小文件地址。仅获取公开文件，不安装或运行软件包；不要把历史文件路径当作永远有效。

2026-10-26 的演练发现：官网探针可能收到带 `cf-mitigated: challenge` 的 403，而仓库 API 与小文件下载正常；部分网页测速汇总曾显示 200，但展开后的最终 HTTPS 响应为 403。因此必须区分“网络连接成功”“正常内容可用”和“实际下载可用”。这只是流程案例，不是 npm 的永久直连结论；每次需要决策时重新验证。
