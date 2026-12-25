# ZhuaTech RecruitAI · 知华 AI 招聘协同平台


## 导入核算台账并核对覆盖范围

入口：登录 /operations.html，打开「台账导入与校验」。本项目字段：记录编号、计划招聘人数、已发Offer数、已接受Offer数、实际到岗数、广告渠道费元、猎头渠道费元、面试工时、面试每小时成本元、计划每到岗预算元。

1. 下载空白模板或填写示例。保存为 UTF-8 CSV，首行为表头，可重新排序。编号和数值务必按文本保存，日期用 YYYY-MM-DD，枚举用字段格式中列出的编码。最多 100 条，1 MiB。现有结果 CSV 与导入模板用途不同。
2. 仅追加会拒绝已有编号；按编号更新并新增会保留未提到的明细；替换全部可能移出旧记录。编号忽略大小写。点击「校验并预览」，核对新增、更新、相同与移出，查看调整前后值。有错误时可下载错误清单，修正原文件后再选取，整批不改动原表。
3. 涉及覆盖时先勾选确认。导入后执行核算；如已设基线可继续对照两期。仍在同一会话、未改变录入或核对日期时可撤销最近一次导入。切换账号、结束本次核算或刷新会清除预览和撤销缓存。

文件解析在当前浏览器完成，只有主动执行核算才向当前服务提交业务字段。此操作不向业务数据库写单，不执行审批或过账。导出文件需自行妥善保管。实现：[ledger-import.js](frontend/public/ledger-import.js)。

## 实际到岗招聘成本与Offer缺口 · 两期差异复核

**共用电脑交接：** 点击「结束本次核算」清除本页凭据、输入、基线和结果。接口返回 401 或 403 时也会清除。此操作不退出原业务系统；交接前请另行退出原系统并妥善处理已下载文件。

登录 [专项业务核算](/operations.html)，核算后点击「设为基线」，调整本期明细或日期，重新核算并点击「对照两期」。同一编号忽略大小写，按结论定位恶化、改善及持续异常，展开指标即可核对实际招聘费用元、每实际到岗成本元、接受未到岗人数、实际到岗缺口、接受后仍未覆盖编制。支持按变化类型筛选、导出带原值和新值的 CSV。缺失不等于整改完成，改善也可能仍待复核。

登录后 POST `/api/operations-review/movement`，提交 `{"baseline":原核算输入,"current":本期核算输入}`（两份均使用 evaluate 的请求格式，整体 256 KiB 及原解析预算）。服务端独立重算，不接受外部指定结论；无审批或业务写入。页面基线只在本次会话中暂存，重新加载后清除。

**追溯录入变化：** 对照两期时，可按编号、核算变化、录入变化联合筛选。录入对照按编号匹配，数值按十进制比较，1.00 与 1 视为相同。核对日期单列，新增和缺失不推算输入差值。CSV 按当前筛选分别列出输入和输出，差值为本期减基线。指标未变化不代表原始输入相同。

## 本次升级：实际到岗招聘成本与Offer缺口

将招聘费用按实际到岗而非已发Offer人数摊分，计算接受未到岗及编制覆盖缺口；不把Offer接受视为已经到岗。

新增已认证的结构化录入工作台（`/operations.html`），支持批量核算、逐条结果依据、分级复核和CSV/完整JSON导出。结果由真实后端算法计算，不是预置演示数字。所有数值精确传递，不调用外部模型。

这是**只读核算**：不写库、不审批、不自动执行财务、签署、销毁或设备控制。输入条件满足不是执行授权。[算法、输入边界与接口说明](docs/OPERATIONS-REVIEW.md)。
## 本次功能更新：面试参与者空闲交集

计算参与者可用时间交集，扣除各自忙碌区间，生成可容纳指定时长的公共时间段，不评价候选人或自动发送邀约。 登录后从「业务计算工具」使用，支持校验与完整结果导出。详见[算法口径、接口和测试说明](docs/AI_OPERATIONS_UPGRADE_20261023.md)。

[简体中文](README.md) | [English](README.en.md)

覆盖职位需求、简历结构化、人才匹配、面试协同和录用分析的企业招聘智能工作台。

由 **上海如静知华信息科技有限公司（知华科技）** 发布维护。官网：[https://www.zhuatech.cn/](https://www.zhuatech.cn/)。

![Java 21](https://img.shields.io/badge/Java-21-4f638e) ![Vue 3](https://img.shields.io/badge/Vue-3-42b883) ![MySQL 8](https://img.shields.io/badge/MySQL-8-4479A1) ![License](https://img.shields.io/badge/license-Non--Commercial-b97958)

## 招聘团队每天真正处理的工作

覆盖职位需求、简历结构化、人才匹配、面试协同和录用分析的企业招聘智能工作台。

系统强调可解释推荐和人工决定：匹配分数用于排序，不自动淘汰候选人，并保留技能命中、差距和顾问复核记录。

## 功能全景

- 管理端：人才获取智能运营台、任务台账、计划排期、规则模板、审核决策、资源监控和运营分析。
- H5 工作台：我的任务、资料查询、智能处理、人工反馈、证据查看和问题升级。
- AI 参考能力：`CandidateMatchService` 提供“候选人与职位可解释匹配”的确定性实现，可替换为企业自有模型。
- 工程能力：JWT 权限、JPA、Flyway、MySQL、演示数据、Docker Compose、响应式 Vue 3 前端。

## 页面预览

### 招聘运营驾驶舱

![招聘运营驾驶舱](docs/images/recruitai-admin.png)

### 招聘顾问 H5

![招聘顾问 H5](docs/images/recruitai-h5.png)

演示账号：管理端 `planner / Demo@2026`，H5 端 `operator / Demo@2026`。截图和演示数据均为虚构内容。

## 本地运行

```bash
cd frontend
npm install
npm run dev:demo
```

浏览器访问 `http://localhost:5173`。后端使用 Java 21、Spring Boot 与 MySQL 8，完整容器方式：

```bash
cp .env.example .env
docker compose up --build
```

Java 包名为 `cn.zhuatech.recruitai`，数据库名为 `zhuatech_recruitai`。API 摘要见 [docs/api.md](docs/api.md)。

## 使用许可与商业授权

本工程仅限个人学习、研究和非商业技术交流，**不得商用**。企业内部生产使用、SaaS、私有化部署、客户交付、收费培训、品牌替换或商业分发，须事先取得上海如静知华信息科技有限公司书面授权。详细条款见 [LICENSE](LICENSE)。

需要  AI 招聘协同平台 私有化部署、模型接入、系统集成或深度定制，请访问[知华科技官网](https://www.zhuatech.cn/)，也可扫码咨询：

| 产品与方案咨询 | 深度开发定制 |
| --- | --- |
| ![微信咨询二维码一](docs/images/zhuatech-wechat-consulting.png) | ![微信咨询二维码二](docs/images/zhuatech-wechat-consulting-2.png) |

SEO：AI招聘系统、简历解析、人才匹配、面试助手、Java招聘系统源码、知华科技、上海如静知华信息科技有限公司。

## 面试公平性门禁

新增 `POST /api/recruitai/insights/interview-fairness`，检查结构化问题、面试官培训、评分卡、受保护属性、面试小组和决策理由，输出 `READY`、`REVIEW` 或 `BLOCK`。

## 企业级招聘推荐发布

新增 `POST /api/enterprise/recruitai/hiring-recommendation-release`，覆盖岗位标准、公平性、解释性、告知、人工决策、申诉、版本和数据保留，返回 `RELEASE / PANEL_REVIEW / BLOCKED`。详见 [推荐治理说明](docs/ENTERPRISE_HIRING_RECOMMENDATION.md)。

## 候选人关键决定审计

`POST /api/enterprise/recruitai/candidate-decision-audit` 对推进、录用或淘汰决定校验岗位证据、AI 告知、公平性、人工责任、评分卡、合理调整、申诉与数据保留，并生成证据覆盖率和稳定审计键。详见[候选人决定审计说明](docs/ENTERPRISE_CANDIDATE_DECISION_AUDIT.md)。

## 候选人数据生命周期

`POST /api/enterprise/recruitai/candidate-data-lifecycle` 根据 AI 处理告知、处理依据、人才库同意、保留期限、删除请求、争议和法律保全输出 `RETAIN / RESTRICT / DELETE`，并明确允许用途与删除范围，避免简历和模型特征无限期留存。
