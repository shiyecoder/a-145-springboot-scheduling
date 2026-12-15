# 基于SpringBoot+Vue的智能排课系统

**项目编号** `A-145`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-145，基于SpringBoot+Vue的智能排课系统」。具体材料以回复为准。

## 项目简介

本系统是一个基于Spring Boot + Vue3的智能排课系统，旨在通过智能优化算法替代传统人工排课，实现课表生成的自动化、智能化与最优化。系统采用前后端分离架构，后端使用Spring Boot + MyBatis，前端使用Vue3 + Element Plus。

因此，开发一套能够自动求解、支持多约束条件、可视化展示课表并支持调课管理的智能排课系统，对于提升教务管理效率、优化教学资源配置具有重要的现实意义。

#### 适用角色

- **管理员(admin)**　系统管理员，拥有所有权限，管理系统配置、用户、角色、菜单等。
- **教务人员(academic)**　教务管理人员，负责基础数据管理、排课操作、课表调整等。
- **教师(teacher)**　教师角色，可查看个人课表、提交时间偏好、申请调课等。
- **角色列表（分页）**　角色名称、角色标识、角色描述、创建时间。
- **删除角色**　校验是否有关联用户。
- **分配菜单**　为角色分配可访问的菜单（树形选择）。

#### 核心功能

- **用户注册**　支持新用户注册，选择角色（教师/教务人员），管理员由系统内置。

**首页仪表盘（Dashboard）**

- **课程总数统计**　数字卡片，显示当前学期课程总数。
- **各院系课程数量分布**　柱状图，按院系统计课程数量。
- **教室使用率统计**　饼图，统计教室已排课/空闲比例。
- **每日课程时段分布**　折线图，统计一周内每天各时段排课数量。

- **新增教室**　教室名称、教室编码、所在楼栋、容纳人数、教室类型（普通/多媒体/实验室）、设备情况。

- **学期列表（分页）**　学期名称、学年、学期（上/下）、开始日期、结束日期、周数、是否当前学期、创建时间。

**教学任务管理**

- **新增教学任务**　学期（下拉选择）、课程（下拉选择）、授课教师（下拉选择）、授课班级（下拉多选）、周课时、总课时。
- **删除教学任务**　校验是否有关联排课结果。

**智能排课**

- **一键排课**　基于遗传算法自动生成课表，显示排课进度。
- **排课结果预览**　以课表形式展示排课结果。
- **冲突检测**　检测并展示排课结果中的冲突信息。

- **课表展示**　以周一到周五 × 时间段的二维表格展示。

**调课管理**

- **调课申请列表（分页）**　申请人、原课程、原时间、原教室、目标时间、目标教室、申请原因、状态、创建时间。
- **发起调课申请**　选择要调整的课程、目标时间段、目标教室、申请原因。

- **课表以周视图展示**　周一至周五 × 各时间段。

- **设置可用时间**　教师标记自己每周各时段的空闲/繁忙状态。

**用户管理**

- **用户列表（分页）**　用户名、姓名、角色、状态、创建时间。
- **新增用户**　用户名、密码、姓名、角色（下拉选择）、状态。

- **注意**　菜单管理页面在菜单列表中隐藏（不在侧边栏显示），仅管理员可通过直接路由访问。分配菜单时也隐藏菜单管理选项。

#### 业务流程与规则

**排课约束管理**

- **约束列表（分页）**　约束名称、约束类型（硬约束/软约束）、约束描述、权重、是否启用、创建时间。
- **新增约束**　约束名称、约束类型、约束描述、权重（1-10）、是否启用。
- **启用/禁用约束**　切换约束的启用状态。

列：约束名称、约束类型（hard/soft 标签彩色）、约束描述、权重（1-10）、是否启用（el-switch）、创建时间。

**空状态处理**

- **课表查询**　未查询前显示 el-empty + 引导文案。查询后无数据显示 el-empty + 提示文案 + ElMessage.info。
- **列表为空**　Element Plus 表格自带「暂无数据」文案。

## 界面截图

[![演示视频 00:09](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-145/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-145/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-145/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-145/02.jpg)

[![用户登录界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-145/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-145/03.jpg)
[![教师调课申请界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-145/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-145/04.jpg)

[![教务调课审批界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-145/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-145/05.jpg)
[![学生课表查询界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-145/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-145/06.jpg)

[![教师管理界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-145/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-145/07.jpg)
[![教室管理界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-145/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-145/08.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-145」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
