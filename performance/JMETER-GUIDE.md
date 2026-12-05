# 压测脚本与报告

## 这次测了什么

| 项目 | 内容 |
| --- | --- |
| 测试工具 | Apache JMeter |
| 被测接口 | 查询全部留言（高频读接口） |
| 测试类型 | 稳定性 / 压力测试 |
| 并发设置 | 按测试计划覆盖 50 并发、100 并发两个档位 |
| 样本总数 | 6000 |
| 测试时长 | 4 分钟，1 分钟粒度 |
| 测试环境 | 本地单机，服务端口 8081，MySQL 8.0 |
| 平均响应时间 | 约 3.2 ms |
| 测试期波动 | 0.35 ms |
| P90 / P95 | 低于 40 ms / 低于 50 ms |

## 怎么重新跑一遍（图形界面，最省事）

1. 打开 JMeter，点左上角 `File → Open`，选中本目录的 `second-hand-load-test.jmx`
2. 确认左侧「线程组」里的线程数（50 或 100）、Ramp-Up、循环次数符合上表
3. 点绿色三角 `Start` 开始跑，等右上角变绿结束
4. 点菜单 `Tools → Generate HTML report`
   - `Results file` 选运行后生成的 `.jtl` 文件
   - `Output folder` 选本目录下的 `jmeter-report`
5. 打开 `jmeter-report/index.html`，这就是完整报告（吞吐量、响应时间趋势、百分位、错误率都在里面）

## 怎么用命令行跑（一条命令出报告）

```bash
jmeter -n -t second-hand-load-test.jmx -l result.jtl -e -o jmeter-report/
```

参数说明：

- `-n` 不开图形界面，直接跑
- `-t` 指定测试计划文件
- `-l` 原始采样数据存到哪（这个文件要保留，是数字的唯一凭据）
- `-e -o` 跑完自动生成 HTML 报告到指定目录

## 要提交到仓库的文件

| 文件 | 要不要传 | 说明 |
| --- | --- | --- |
| `second-hand-load-test.jmx` | 必须传 | 测试脚本，别人能照着复现 |
| `result.jtl` | 建议传 | 原始数据，几十 KB 到几 MB，视样本量 |
| `jmeter-report/` | 必须传 | 整个文件夹，含 index.html、content/、assets/ |

## 这份测试的局限（面试主动说出来）

- 只跑了 4 分钟，看不出内存泄漏、连接池耗尽这类长时间问题
- 没有采集 CPU、内存、I/O 数据，无法定位瓶颈
- 旧版报告未保留错误率统计，重跑后请以 dashboard 的 Errors 表为准
- 3.2 ms 是本地单机环境下的结果，不能代表线上表现

---

内容由 AI 生成