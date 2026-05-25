# 明道云 V3 建表请求体参考手册

> 面向工作表设计者：对照本文档设计字段、写出请求体 JSON，粘贴到 HAP 建表调度页直接建表。
>
> URL、Header、AppKey/Sign 均通过调度页配置管理，本文档只关注请求体内容。

---

## 一、请求体结构

### 顶层参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `name` | string | **是** | 工作表显示名称 |
| `alias` | string | **是** | 英文别名，纯英文，全局唯一 |
| `fields` | array | **是** | 字段列表，每个元素为一个字段对象 |
| `sectionId` | string | 否 | 所在分组 ID。不填则建在根目录，也可在调度页下拉选择 |
| `icon` | string | 否 | 图标文件名，如 `"12_2_book"` |
| `createDefaultView` | boolean | 否 | `false` 跳过默认视图创建 |
| `returnData` | boolean | 否 | `true` 时响应中返回每个字段的 fieldId |

> `appId` 由 AppKey 自动确定，不需要在 body 中写。

### 最小示例

```json
{
  "name": "my_sheet",
  "alias": "my_sheet",
  "fields": [
    { "name": "title", "alias": "biz_title", "type": "Text" }
  ]
}
```

---

## 二、字段通用属性

每个 `fields` 数组元素是一个字段对象，以下是所有字段类型共有的属性。

### 必填属性

| 参数 | 类型 | 说明 |
|------|------|------|
| `name` | string | 字段显示名称 |
| `alias` | string | 英文别名，全局唯一，建议 `biz_` 前缀。Formula / DateFormula 通过别名引用其他字段 |
| `type` | string | 字段类型，取值见第三节 |

### 可选通用属性

| 参数 | 类型 | 默认 | 说明 |
|------|------|------|------|
| `isTitle` | boolean | false | 标题字段，每表**仅一个**。仅 `Text` / `AutoNumber` / `Date` / `DateTime` / `Collaborator` / `Location` 可设 |
| `required` | boolean | false | 必填。**`AutoNumber` / `Formula` / `Collaborator` / `Divider` 不可设为 true** |
| `isReadOnly` | boolean | false | 只读 |
| `isUnique` | boolean | false | 唯一值 |
| `isHiddenOnCreate` | boolean | false | 新建记录时隐藏 |
| `subType` | integer | — | 部分类型必传，见各类型说明 |
| `precision` | integer | — | 小数位数 0-14（`Number` / `Currency` / `Formula`） |
| `max` | integer | — | 最大分值 1-10（`Rating`） |
| `options` | array | — | 选项列表（`SingleSelect` / `MultipleSelect` / `Dropdown`） |
| `config` | object | — | 类型相关高级配置，见各类型详解 |
| `dataSource` | string | — | **`Relation` 专用**：目标工作表 ID 或 `"selfRelation"`，放在字段顶层 |
| `defaultValue` | array | — | 默认值，见第五节 |

---

## 三、字段类型速查

| type | 用途 | options | config | subType | defaultValue |
|------|------|:---:|:---:|:---:|:---:|
| `Text` | 文本（单行/多行/Markdown） | — | textMode | — | static / field |
| `RichText` | 富文本编辑器 | — | — | — | — |
| `Number` | 数值 | — | precision | — | static / field |
| `Currency` | 金额 | — | code | — | static / field |
| `SingleSelect` | 单选（≤5 选项） | **必** | isColorOptions | — | static / field |
| `MultipleSelect` | 多选 | **必** | isColorOptions | — | static / field |
| `Dropdown` | 下拉（单选/多选） | **必** | isMultiple | — | static / field |
| `Checkbox` | 是/否 | — | — | — | — |
| `Rating` | 评分 1-10 | — | — | — | static / field |
| `Date` | 日期 | — | format | — | static / now / field |
| `DateTime` | 日期时间 | — | format | — | static / now / field |
| `Time` | 时间 | — | format | — | — |
| `Collaborator` | 人员 | — | isMultiple | **0或1** | currentUser / field |
| `Department` | 部门 | — | — | **0** | currentUser / field |
| `Role` | 角色 | — | isMultiple | — | field |
| `PhoneNumber` | 手机号 | — | — | — | static / currentUser / field |
| `LandlinePhone` | 座机号 | — | — | — | static / field |
| `Email` | 邮箱 | — | — | — | static / currentUser / field |
| `Location` | 地理坐标 | — | — | — | currentLocation / field |
| `Region` | 行政区划 | — | — | — | field |
| `Formula` | 数值公式 | — | expression | — | — |
| `DateFormula` | 日期公式 | — | formulaType + 时间引用 | — | — |
| `AutoNumber` | 自动编号 | — | rules | — | — |
| `Relation` | 关联记录 | — | isMultiple / displayMode 等 | — | — |
| `Attachment` | 附件 | — | — | **0** | — |
| `Divider` | 分段线 | — | — | — | — |

---

## 四、字段类型详解

### 4.1 Text — 文本

三种模式，通过 `config.textMode` 切换。

| 模式 | textMode | 适用场景 |
|------|----------|---------|
| 单行 | `"singleLine"` | 短标题、名称、编号 |
| 多行 | `"multiLine"` | 描述、备注、长文本 |
| Markdown | `"markdown"` | 富文本排版 |

```json
// 单行（标题字段）
{ "name": "title", "alias": "biz_title", "type": "Text", "isTitle": true,
  "config": { "textMode": "singleLine" } }

// 多行
{ "name": "remark", "alias": "biz_remark", "type": "Text",
  "config": { "textMode": "multiLine" } }
```

### 4.2 Number / Currency — 数值和金额

| 参数 | 说明 |
|------|------|
| `precision` | 小数位数 0-14，字段顶层属性 |
| `config.code` | Currency 专用，货币代码如 `"CNY"` |

```json
// 数值
{ "name": "quantity", "alias": "biz_qty", "type": "Number", "precision": 0 }

// 金额
{ "name": "amount", "alias": "biz_amount", "type": "Currency",
  "config": { "code": "CNY" }, "precision": 2 }
```

### 4.3 SingleSelect / MultipleSelect / Dropdown — 选项

**选择原则**：选项 ≤5 且需全部可见 → `SingleSelect`；选项 >5 → `Dropdown`；多选 → `MultipleSelect`（或 `Dropdown` + `config.isMultiple`）。

**options 结构**：

| 字段 | 类型 | 说明 |
|------|------|------|
| `key` | string | 唯一标识，自行生成 UUID |
| `value` | string | 选项显示文本（**支持中文**） |
| `index` | integer | 排序序号，从 1 递增 |
| `isDelete` | boolean | 固定 `false` |

**config**：

| 参数 | 类型 | 适用 | 说明 |
|------|------|------|------|
| `isMultiple` | boolean | Dropdown | `true` 变多选下拉 |
| `isColorOptions` | boolean | 三类均适用 | 启用选项颜色 |

```json
// 下拉单选
{ "name": "type", "alias": "biz_type", "type": "Dropdown", "required": true,
  "options": [
    { "key": "k1", "value": "紧急", "index": 1, "isDelete": false },
    { "key": "k2", "value": "一般", "index": 2, "isDelete": false }
  ] }

// 多选
{ "name": "tags", "alias": "biz_tags", "type": "MultipleSelect",
  "options": [
    { "key": "t1", "value": "加急", "index": 1, "isDelete": false },
    { "key": "t2", "value": "重要", "index": 2, "isDelete": false }
  ] }
```

### 4.4 Checkbox / Rating — 布尔和评分

```json
// 布尔
{ "name": "is_active", "alias": "biz_active", "type": "Checkbox" }

// 评分 1-5
{ "name": "score", "alias": "biz_score", "type": "Rating", "max": 5 }
```

### 4.5 Date / DateTime / Time — 时间

`config.format` 设置格式：

| type | 常用 format |
|------|------------|
| `Date` | `"yyyy-MM-dd"` |
| `DateTime` | `"YYYY-MM-DD HH:mm"` |
| `Time` | `"HH:mm"` |

```json
{ "name": "start_time", "alias": "biz_start", "type": "DateTime", "required": true,
  "config": { "format": "YYYY-MM-DD HH:mm" },
  "defaultValue": [{ "source": "system", "value": "now" }] }
```

### 4.6 Collaborator / Department / Role — 人员和组织

| 参数 | 说明 |
|------|------|
| `subType` | `0` = 单选，`1` = 多选（Collaborator 和 Role 适用）。**必须传** |
| `config.isMultiple` | `true` = 多选（等效 subType:1） |

> `required` 对 Collaborator 不可设为 `true`。

```json
// 单人
{ "name": "reporter", "alias": "biz_reporter", "type": "Collaborator", "subType": 0,
  "defaultValue": [{ "source": "system", "value": "currentUser" }] }

// 多人
{ "name": "approvers", "alias": "biz_approvers", "type": "Collaborator", "subType": 1 }

// 部门
{ "name": "dept", "alias": "biz_dept", "type": "Department", "subType": 0 }
```

### 4.7 联系方式 — PhoneNumber / LandlinePhone / Email / Location

```json
{ "name": "phone", "alias": "biz_phone", "type": "PhoneNumber" }
{ "name": "email", "alias": "biz_email", "type": "Email",
  "defaultValue": [{ "source": "system", "value": "currentUser" }] }
{ "name": "location", "alias": "biz_loc", "type": "Location" }
```

### 4.8 Formula — 数值公式

通过 `$alias$` 引用本表其他字段。

```json
{ "name": "tax", "alias": "biz_tax", "type": "Formula",
  "config": { "expression": "$biz_amount$ * 0.13" }, "precision": 2 }
```

### 4.9 DateFormula — 日期公式

三种模式：

| formulaType | 用途 | 关键参数 |
|------------|------|---------|
| `dateDiff` | 两个时间的差值 | `startTime`、`endTime`、`outputUnit`(h/d/m) |
| `dateOffset` | 时间 + 偏移量 | `targetTime`、`offset`（如 `"+$biz_days$d"`） |
| `dateNowDiff` | 目标时间距离现在 | `targetTime`、`direction`(`targetMinusNow`/`nowMinusTarget`)、`outputUnit` |

时间引用通过 `{"source":"field","field":"字段alias"}` 指定。

```json
// 时长计算
{ "name": "duration_hours", "alias": "biz_duration", "type": "DateFormula",
  "config": {
    "formulaType": "dateDiff",
    "startTime": { "source": "field", "field": "biz_start" },
    "endTime":   { "source": "field", "field": "biz_end" },
    "outputUnit": "h", "precision": 1
  } }

// 剩余天数
{ "name": "days_left", "alias": "biz_days_left", "type": "DateFormula",
  "config": {
    "formulaType": "dateNowDiff",
    "targetTime": { "source": "field", "field": "biz_deadline" },
    "direction": "targetMinusNow", "outputUnit": "d", "precision": 0
  } }
```

### 4.10 AutoNumber — 自动编号

```json
{ "name": "serial_no", "alias": "biz_serial", "type": "AutoNumber",
  "config": { "rules": [...] } }
```

### 4.11 Relation — 关联记录

| 参数 | 位置 | 说明 |
|------|------|------|
| `dataSource` | **字段顶层** | 目标工作表 worksheetId，或 `"selfRelation"` 自关联 |
| `config.isMultiple` | config | 是否多选 |
| `config.displayMode` | config | 展示模式 |
| `config.showFields` | config | 展示哪些字段的 alias |

```json
// 关联他表
{ "name": "project", "alias": "biz_project", "type": "Relation",
  "dataSource": "69dbc4c365048769b9ebf469",
  "config": { "isMultiple": false, "displayMode": 0,
              "showFields": ["biz_name"] } }

// 自关联（如上级任务）
{ "name": "parent", "alias": "biz_parent", "type": "Relation",
  "dataSource": "selfRelation",
  "config": { "isMultiple": false, "displayMode": 0 } }
```

### 4.12 Attachment / Region / Divider

```json
{ "name": "file", "alias": "biz_file", "type": "Attachment", "subType": 0 }
{ "name": "area", "alias": "biz_area", "type": "Region" }
{ "name": "div1", "alias": "biz_div1", "type": "Divider" }
```

---

## 五、defaultValue 默认值

统一传数组。支持四种来源：

| source | 说明 | 示例 |
|--------|------|------|
| `"static"` | 静态值 | `{"source":"static","value":"待处理"}` |
| `"system"` | 系统值 | `{"source":"system","value":"currentUser"}` |
| `"field"` | 本表字段值 | `{"source":"field","field":"biz_name"}` |
| `"relation"` | 关联记录字段值 | `{"source":"relation","relationField":"biz_rel","field":"biz_yyy"}` |

**系统值可选项**：

| 值 | 适用类型 |
|----|---------|
| `"now"` | Date / DateTime |
| `"currentUser"` | Collaborator / Department / PhoneNumber / Email |
| `"currentLocation"` | Location |

```json
{ "name": "applicant", "alias": "biz_applicant", "type": "Collaborator", "subType": 0,
  "defaultValue": [{ "source": "system", "value": "currentUser" }] }

{ "name": "date", "alias": "biz_date", "type": "Date",
  "defaultValue": [{ "source": "system", "value": "now" }] }

{ "name": "status", "alias": "biz_status", "type": "SingleSelect",
  "options": [{ "key": "s1", "value": "待处理", "index": 1, "isDelete": false }],
  "defaultValue": [{ "source": "static", "value": "待处理" }] }
```

### 各类型 defaultValue 支持矩阵

| 字段类型 | 允许多值 | static | system | field/relation |
|----------|:---:|:---:|:---:|:---:|
| Text | ✅ | ✅ | — | ✅ |
| Number / Currency | — | ✅ | — | ✅ |
| SingleSelect | — | ✅ | — | ✅ |
| MultipleSelect / Dropdown | ✅ | ✅ | — | ✅ |
| Date / DateTime | — | ✅ | now | ✅ |
| Collaborator / Department | isMultiple | — | currentUser | ✅ |
| Role | isMultiple | — | — | ✅ |
| PhoneNumber / Email | — | ✅ | currentUser | ✅ |
| LandlinePhone | — | ✅ | — | ✅ |
| Region | — | — | — | ✅ |
| Rating | — | ✅ | — | ✅ |
| Location | — | — | currentLocation | ✅ |

---

## 六、完整示例

以下是一个设备维修工单的完整请求体，覆盖 9 种常用字段类型：

```json
{
  "name": "Equipment Repair Order",
  "alias": "repair_order",
  "fields": [
    {
      "name": "title",
      "alias": "biz_title",
      "type": "Text",
      "isTitle": true,
      "required": true,
      "config": { "textMode": "singleLine" }
    },
    {
      "name": "equipment",
      "alias": "biz_equipment",
      "type": "Text",
      "required": true,
      "config": { "textMode": "singleLine" }
    },
    {
      "name": "fault_desc",
      "alias": "biz_fault",
      "type": "Text",
      "required": true,
      "config": { "textMode": "multiLine" }
    },
    {
      "name": "urgency",
      "alias": "biz_urgency",
      "type": "Dropdown",
      "required": true,
      "options": [
        { "key": "k1", "value": "紧急", "index": 1, "isDelete": false },
        { "key": "k2", "value": "一般", "index": 2, "isDelete": false },
        { "key": "k3", "value": "低", "index": 3, "isDelete": false }
      ]
    },
    {
      "name": "reporter",
      "alias": "biz_reporter",
      "type": "Collaborator",
      "subType": 0,
      "defaultValue": [{ "source": "system", "value": "currentUser" }]
    },
    {
      "name": "department",
      "alias": "biz_dept",
      "type": "Department",
      "subType": 0
    },
    {
      "name": "report_date",
      "alias": "biz_report_date",
      "type": "DateTime",
      "required": true,
      "config": { "format": "YYYY-MM-DD HH:mm" },
      "defaultValue": [{ "source": "system", "value": "now" }]
    },
    {
      "name": "status",
      "alias": "biz_status",
      "type": "SingleSelect",
      "required": true,
      "options": [
        { "key": "s1", "value": "待处理", "index": 1, "isDelete": false },
        { "key": "s2", "value": "维修中", "index": 2, "isDelete": false },
        { "key": "s3", "value": "已完成", "index": 3, "isDelete": false }
      ],
      "defaultValue": [{ "source": "static", "value": "待处理" }]
    },
    {
      "name": "cost",
      "alias": "biz_cost",
      "type": "Currency",
      "config": { "code": "CNY" },
      "precision": 2
    },
    {
      "name": "remark",
      "alias": "biz_remark",
      "type": "Text",
      "config": { "textMode": "multiLine" }
    },
    {
      "name": "attachment",
      "alias": "biz_attachment",
      "type": "Attachment",
      "subType": 0
    }
  ]
}
```

---

## 七、注意事项

1. **字段 `type` 必须是字符串**（`"Text"` 而非 `1`）
2. **`alias` 必须全局唯一**，建议 `biz_` 前缀；`Formula` / `DateFormula` 通过 alias 引用字段
3. **`options` 的 key 自行生成**，UUID 或简单字符串均可；`value` 支持中文
4. **`Relation.dataSource` 在字段顶层**，不在 `config` 内；必须传真实 `worksheetId` 或 `"selfRelation"`
5. **`required` 限制**：`AutoNumber` / `Formula` / `Collaborator` / `Divider` 不可设为 `true`
6. **`isTitle` 限制**：仅 `Text` / `AutoNumber` / `Date` / `DateTime` / `Collaborator` / `Location` 可设；`RichText` 不支持
7. **`Collaborator` / `Department` / `Attachment` 必须传 `subType`**
8. **V3 为 beta 版本**，接口行为可能变动
