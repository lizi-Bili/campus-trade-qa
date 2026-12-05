# 接口测试说明

用 Apifox 对三个核心接口做功能与参数校验测试，服务本地运行在 8081 端口。

| # | 接口 | 方法 | 地址 | 参数 | 预期状态码 | 预期响应 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 用户登录 | GET | `/user/login` | accountNumber, userPassword | 200 | `/index`（普通用户登录成功跳转路径） |
| 2 | 查询留言 | GET | `/message/info` | id | 200 | `/details` |
| 3 | 发布留言 | POST | `/message/send` | user_Id（查询参数）+ 请求体 | 200 | `/details` |

## 请求示例

```
GET  http://localhost:8081/user/login?accountNumber=11&userPassword=11
GET  http://localhost:8081/message/info?id=48
POST http://localhost:8081/message/send?user_Id=14
```

## 测试结果

| 接口 | 状态码 | 响应体 | 结论 |
| --- | --- | --- | --- |
| 用户登录 | 200 OK | 正确返回跳转路径 | 通过 |
| 查询留言 | 200 OK | 留言详情完整，字段无缺失 | 通过 |
| 发布留言 | 200 OK | 返回详情页路径，留言可查 | 通过 |

## 发现的问题

接口层面整体响应正常，但参数校验偏弱：非法 id（负数、超大值、非数字）、空 user_Id 等场景缺少明确错误码与提示，仅靠数据库层报错兜底。该问题已合并记录在缺陷 #11「请求参数验证不完整」。

## 建议

- 统一响应结构（code / message / data），避免直接返回跳转路径
- 参数层接入 `@Valid` 校验，非法输入返回 400 而非 500
- 对越权访问（如查询他人留言）补充鉴权断言，对应缺陷 #7

---

内容由 AI 生成