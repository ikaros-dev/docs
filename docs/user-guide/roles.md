---
title: 角色与权限
description: 管理用户角色和权限，实现细粒度的访问控制。
---

Ikaros 提供了角色（Role）和权限（Authority）管理功能，方便对多用户进行细粒度的访问控制。

## 角色管理

角色是一组权限的集合，系统默认包含以下角色：

- **admin** — 管理员，拥有所有权限
- **user** — 普通用户，可查看和管理自己的内容

### 获取角色列表

```bash
GET /api/v1/roles
```

### 创建角色

```bash
POST /api/v1/role
Content-Type: application/json

{
  "name": "editor",
  "displayName": "编辑者",
  "description": "内容编辑角色"
}
```

### 更新角色

```bash
PUT /api/v1/role
Content-Type: application/json

{
  "id": "角色UUID",
  "name": "editor",
  "displayName": "编辑者",
  "description": "可编辑内容"
}
```

### 删除角色

```bash
DELETE /api/v1/role/id/{roleId}
```

## 权限管理

权限（Authority）定义了用户能执行的具体操作。

### 创建权限

```bash
POST /api/v1/authority
Content-Type: application/json

{
  "allow": true,
  "type": "SUBJECT",
  "target": "write",
  "authority": "ikaros:subject:write"
}
```

### 查询权限列表

```bash
GET /api/v1/authorities?page=0&size=20
```

可选参数：

| 参数 | 说明 |
|------|------|
| page | 页码（从0开始） |
| size | 每页数量 |
| type | 权限类型筛选 |
| target | 操作目标筛选 |

## 角色-权限关联

### 为角色添加权限

```bash
POST /api/v1/role/authorities
Content-Type: application/json

{
  "roleId": "角色UUID",
  "authorityIds": ["权限1ID", "权限2ID"]
}
```

### 查询角色的权限

```bash
GET /api/v1/role/authorities/roleId/{roleId}
```

### 移除角色的权限

```bash
DELETE /api/v1/role/authorities
Content-Type: application/json

{
  "roleId": "角色UUID",
  "authorityIds": ["权限1ID", "权限2ID"]
}
```

## 用户-角色关联

### 为用户分配角色

```bash
POST /api/v1/user/roles
Content-Type: application/json

{
  "userId": "用户UUID",
  "roleIds": ["角色ID1", "角色ID2"]
}
```

### 查询用户的角色

```bash
GET /api/v1/user/roles/{userId}
```

### 移除用户的角色

```bash
DELETE /api/v1/user/roles
Content-Type: application/json

{
  "userId": "用户UUID",
  "roleIds": ["角色ID1", "角色ID2"]
}
```

## 典型配置场景

### 只读访客

新建只读角色，仅赋予查看条目的权限，适合给朋友分享媒体库但不允许修改。

### 内容编辑者

新建编辑角色，赋予条目和附件的读写权限，允许协助整理媒体库但无法管理用户和系统设置。

### 管理员

管理员拥有全部权限，适合负责整个服务器运维的人员。
