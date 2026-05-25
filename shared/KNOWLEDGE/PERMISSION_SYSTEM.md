# 权限体系

## 数据来源

所有组织、用户、角色数据由 i助手（明道）管理，通过实时同步写入 `common_db`。设计时直接查询 MySQL，运行时通过帆软全局变量获取当前用户信息。

## 核心表结构

### employee_info — 员工信息

| 字段 | 类型 | 说明 |
|------|------|------|
| `employee_oa` | VARCHAR(255) | OA 账号（关联帆软 `$fine_username`） |
| `employee_nm` | VARCHAR(255) | 员工姓名 |
| `dept_id` | VARCHAR(255) | 所在部门 ID |
| `ihr_dept_id` | VARCHAR(255) | HR 部门 ID |
| `ihr_dept_id_p` | VARCHAR(255) | 上级 HR 部门 ID |
| `post_id` | VARCHAR(128) | 岗位 ID |
| `employee_on_job` | VARCHAR(4) | 在职状态 |

### dept_info — 部门信息

| 字段 | 类型 | 说明 |
|------|------|------|
| `dept_id` | VARCHAR(64) | 部门 ID |
| `dept_nm` | VARCHAR(64) | 部门名称 |
| `dept_leader_oa` | VARCHAR(64) | 部门负责人 OA |
| `supervisor_oa` | VARCHAR(64) | 主管 OA |
| `dept_clerical_oa` | VARCHAR(300) | 部门文员（多人，逗号分隔） |
| `deputy_leader_oa` | VARCHAR(512) | 副职领导 |
| `firm_leader_oa` | VARCHAR(300) | 公司领导 |
| `biz_unit` | VARCHAR(16) | 业务单元 |
| `dept_type` | VARCHAR(8) | 部门类型 |

> 关键：部门表内嵌了各关键领导岗位的 OA 账号。审批流程设计时如需"部门负责人审批"，可直接读取此表。

### dept_gather_hrm — 部门层级映射

| 字段 | 类型 | 说明 |
|------|------|------|
| `ori_dept_id` | VARCHAR(64) | 原始部门 ID |
| `dept_id` | VARCHAR(64) | 当前部门 ID |
| `main_dept_id` | VARCHAR(64) | 上级主管部 ID |
| `biz_unit` | VARCHAR(16) | 业务单元 |

> 用于查询部门的层级归属关系。

### am_role_info — 角色定义

| 字段 | 类型 | 说明 |
|------|------|------|
| `role_id` | VARCHAR(128) | 角色 ID |
| `role_name` | VARCHAR(1024) | 角色显示名 |
| `app_name` | VARCHAR(1024) | 所属应用 |
| `platform_tags` | VARCHAR(64) | 平台标签 |
| `fr_role_id` | VARCHAR(128) | 对应帆软角色 ID |

### am_user_role — 用户-角色关联

| 字段 | 类型 | 说明 |
|------|------|------|
| `user_no` | VARCHAR(64) | 用户标识（关联 `employee_info.employee_oa`） |
| `role_id` | VARCHAR(128) | 角色 ID（关联 `am_role_info.role_id`） |
| `status` | VARCHAR(64) | 状态（启用/停用） |

## 帆软全局变量

设计帆软页面权限时，SQL 中可使用以下变量：

| 变量 | 说明 | 用法 |
|------|------|------|
| `$fine_username` | 当前登录用户 OA | `'${fine_username}'` |
| `$fine_role` | 当前用户角色列表（数组） | `INARRAY("角色名", $fine_role)` |
| `$fine_dept` | 当前用户部门名称 | `'${fine_dept}'` |
| 自定义全局参数 | 如 `dept_id` | `'${dept_id}'` |

## 权限模式速查

### 模式一：按部门隔离

用户只能看本部门数据。前提：业务表有 `dept_id` 字段。

```sql
WHERE dept_id = '${dept_id}'
```

### 模式二：按角色控制

管理员看全部，普通用户按部门隔离。

```sql
WHERE 1=1
  ${if(INARRAY("决策系统-管理员", $fine_role) > 0, "",
        "AND dept_id = '" + $dept_id + "'")}
```

### 模式三：按用户隔离

用户只能看自己创建的数据。前提：业务表有 `created_by` 字段。

```sql
WHERE created_by = '${fine_username}'
```

### 模式四：组合权限

```sql
WHERE 1=1
  ${if(INARRAY("管理员", $fine_role) > 0, "",
        "AND dept_id = '" + $dept_id + "'")}
  AND status = '已审核'
```

## 设计阶段确认清单

设计权限时必须明确：

| # | 确认项 | 示例 |
|---|--------|------|
| 1 | 是否需要数据权限控制？ | 是 |
| 2 | 需要哪些角色？ | "决策系统-管理员"、"部门负责人" |
| 3 | 角色是否已存在于 am_role_info？ | 查表确认 |
| 4 | 需要部门隔离吗？业务表有 dept_id 吗？ | 有 |
| 5 | 权限模式是哪一种？ | 模式二 |
| 6 | 各角色对应的页面可见性和操作权限？ | 管理员：全部；普通用户：仅查看本部门 |
