# 校园二手交易平台 · 测试与质量保障

课程综合实训项目的测试成果归档。被测系统是一个基于 Spring Boot + Spring Cloud（Nacos 注册中心、Gateway 网关）+ MyBatis + MySQL + Redis 的校园二手交易平台，前后端分离，前端 Vue，后端拆成用户、商品、订单、文件、消息、网关 6 个服务。

> 被测系统是课程实训项目，基于公开教程示例二次开发。本仓库只收录我本人负责的测试与质量保障产出。

## 我负责的部分

- 订单模块后端开发：基于 JDK DelayQueue 实现订单超时自动取消，维护订单与商品状态流转
- 系统测试：白盒用例设计、黑盒用例设计、接口测试、JMeter 性能测试、缺陷定位与回归

## 测试覆盖

| 类型 | 方法 | 用例数 | 产物位置 |
| --- | --- | --- | --- |
| 白盒 | 语句 / 判定 / 条件 / 判定-条件 / 基本路径 / 循环 | 28 | `test-design/white-box-cases.md` |
| 黑盒 | 等价类 / 边界值 / 因果图 / 场景法 / 状态图 | 约 30 | `test-design/black-box-cases.md` |
| 接口 | 登录、查询留言、发布留言 | 3 个接口 | `test-design/api-test.md` |
| 性能 | JMeter 稳定性压测 | 6000 样本 | `performance/` |

## 性能测试结果

| 指标 | 实测值 | 判定 |
| --- | --- | --- |
| 测试环境 | 本地单机，被测接口：查询全部留言 | — |
| 样本总数 | 6000 | — |
| 平均响应时间 | 约 3.2 ms | 达标 |
| 测试期波动 | 0.35 ms | 极稳定 |
| P90 | 低于 40 ms | 达标 |
| P95 | 低于 50 ms | 达标 |

测试时长 4 分钟，1 分钟粒度。原始报告与重跑方法见 [`performance/JMETER-GUIDE.md`](performance/JMETER-GUIDE.md)。

## 发现的缺陷

共 16 个：高严重性 2 个、中 11 个、低 3 个，完整清单见 [`defects.md`](defects.md)。

典型的几类：

- **权限缺失**：未校验当前用户身份即可读取他人订单、留言、地址
- **数据一致性**：注册未校验账号唯一性；新增地址未关联当前用户 ID
- **安全**：Cookie 未设置 HttpOnly / Secure
- **健壮性**：缺少全局异常处理、请求参数校验不完整、缺少请求限流
- **性能**：数据库连接池未配置参数

## 如何复现压测

```bash
jmeter -n -t performance/second-hand-load-test.jmx -l performance/result.jtl -e -o performance/jmeter-report/
```

跑完打开 `performance/jmeter-report/index.html` 即可看到吞吐量、响应时间趋势、百分位分布和错误率。

## 后续改进

- 压测时长从 4 分钟延长到 15–30 分钟，验证长时间运行的稳定性（内存泄漏、连接池耗尽）
- 补充 CPU、内存、I/O 监控数据
- 以 3.2 ms 建立响应时间基线，每次发布前做性能回归
- 把白盒用例从"打印输出"升级为带断言的真实单元测试（Mockito 打桩 Mapper + 调用 Service 方法 + JaCoCo 覆盖率）

---

内容由 AI 生成