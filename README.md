# 供应商准入与绩效评价管理系统

**项目编号** `005`  
**技术栈** Spring Boot / Vue / MySQL

**项目源码收费出售。** 需要源码、SQL 或配套资料，请通过[购买说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「购买项目 005，供应商准入与绩效评价管理系统」。具体价格、材料清单与交付方式以双方确认为准。

## 项目简介

系统用于企业供应商生命周期管理，覆盖潜在供应商申请、资质审核、现场评审、合格名录、定期绩效评价、整改、降级和黑名单。

#### 适用角色

- **供应商联系人**　注册申请、维护信息、上传证照和提交整改。
- **采购专员**　受理申请、维护供货类目、发起评价和跟进整改。
- **评审人员**　核验资质、完成评分和填写审核意见。
- **采购管理员**　维护标准、审批准入/淘汰、管理名录和统计。

#### 核心功能

**准入申请**

维护企业基本信息、统一信用代码、联系人、供货类目、主要客户和产能说明。按供应类目要求上传不同的证照，系统校验必填材料和有效期。采购专员进行形式审查，可退回补充。通过后进入专业评审。评审可包含质量、技术、交付、价格和服务多个维度，支持多人独立评分。

**合格名录与证照**

评审通过后进入合格名录，设置等级、可供类目和有效期。证照支持换证、作废和历史版本，过期证照未更新时暂停合作资格。供应商信息变更需要提交申请，审核通过后覆盖当前版本。

**绩效评价与退出**

按月、季度或年度创建评价任务，对质量合格率、准时交付率、价格、响应和投诉进行评分。评价模板可设指标、权重、评分人和等级阈值，系统自动汇总。低于阈值时生成整改任务，供应商提交措施，采购专员验证。连续不合格可发起降级、暂停或黑名单审批，黑名单必须记录原因和期限。

准入申请与绩效评价列表默认按“待本人处理优先、更新时间倒序”排列，并提供全部、待办、处理中、已完成和异常等快捷标签。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

系统把交付及时率、质量合格率、价格稳定性、服务响应和资质风险换算为百分制，按月形成A至D级供应商。每个指标权重可配置，评级变化必须保留指标明细和调整原因。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

- **等级变化时间轴**　单独呈现“供应商动态分层模型”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态与数据规则**

- **准入**　草稿→形式审查→专业评审→待审批→已准入/已拒绝。
- **供应商状态**　潜在、合格、暂停、限期整改、黑名单、已退出。
- 同一统一信用代码不允许重复准入，黑名单期间不可新增合作类目。
- 评分发布后不可修改，如需更正必须作废并重新评价。

- **主流程**　待提交→准入审核→现场评估→已准入/已驳回→合作评价→分级调整。

#### 系统设计

**技术要求**

营业执照、资质证书、评审照片使用上传组件，证照到期产生站内预警。外部供应商与内部用户使用不同菜单和数据权限。

#### 可演示的业务场景

**统计与验收**

图表展示供应商等级分布、类目分布、准入趋势、证照到期、绩效排名和整改完成率。验收覆盖材料退回、多人评分、证照过期、整改验证、暂停/恢复、黑名单限制和数据权限。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/005/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/005/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/005/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/005/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/005/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/005/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/005/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/005/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/005/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/005/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/005/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/005/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/005/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/005/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/005/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/005/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/005/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/005/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/005/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/005/10.jpg)

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
