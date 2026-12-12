---
title: 标签管理
description: 为条目和附件添加标签，方便分类管理。
---

Ikaros 支持为条目（Subject）和附件（Attachment）添加标签，方便您对内容进行分类管理和快速检索。

## 标签类型

标签分为两种类型：

- **SUBJECT（条目标签）** — 用于标记条目，如"番剧推荐"、"经典动画"、"新番"等
- **ATTACHMENT（附件标签）** — 用于标记附件，如"字幕"、"封面图"、"主题曲"等

## 创建标签

```bash
POST /api/v1/tag
Content-Type: application/json

{
  "name": "我的标签",
  "type": "SUBJECT",
  "masterId": "条目UUID"
}
```

参数说明：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | string | 是 | 标签名称 |
| type | string | 是 | 标签类型：`SUBJECT` 或 `ATTACHMENT` |
| masterId | string | 否 | 关联的条目或附件 ID，不填则创建全局标签 |

## 查询标签

### 按条件查询

```bash
GET /api/v1/tags/condition?type=SUBJECT&name=动画
```

可选参数：

| 参数 | 说明 |
|------|------|
| type | 标签类型筛选 |
| masterId | 关联对象 ID 筛选 |
| name | 标签名称模糊搜索 |

### 查询条目的标签

```bash
GET /api/v1/tags/subject/subjectId/{subjectId}
```

### 查询附件的标签

```bash
GET /api/v1/tags/attachment/attachmentId/{attachmentId}
```

## 删除标签

### 按 ID 删除

```bash
DELETE /api/v1/tag/id/{id}
```

### 按条件删除

```bash
DELETE /api/v1/tag/condition?type=SUBJECT&name=我的标签&masterId=条目UUID
```

## 使用场景

**整理番剧：** 给不同类型的番剧打上标签（"热血"、"治愈"、"搞笑"），方便后续按标签筛选查看。

**管理附件：** 给同一部番剧的封面图、字幕、主题曲分别打上标签，便于附件管理。

**协作标记：** 多人协作时可以通过标签系统共享标记，方便团队成员快速定位内容。
