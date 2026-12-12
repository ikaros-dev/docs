---
title: 自定义路由
description: Ikaros 的自定义资源路由系统，支持像 Kubernetes CRD 一样注册自定义资源并自动生成 RESTful API。
---

Ikaros 提供了一套类似 Kubernetes Custom Resource 的自定义资源系统。开发者可以通过注解定义自定义资源，系统会自动为其生成完整的 RESTful CRUD API 路由。

## 核心概念

### 自定义资源（Custom Resource）

通过 `@Custom` 注解定义一个自定义资源，包含以下属性：

| 属性 | 说明 | 示例 |
|------|------|------|
| `group` | API 分组 | `"myapp.ikaros.run"` |
| `version` | API 版本 | `"v1"` |
| `kind` | 资源类型名称 | `"Bookmark"` |
| `singular` | 单数形式 | `"bookmark"` |
| `plural` | 复数形式 | `"bookmarks"` |

### API 路由规则

注册自定义资源后，系统会自动生成以下 RESTful API：

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/apis/{group}/{version}/{plural}` | 查询所有资源 |
| GET | `/apis/{group}/{version}/{plural}?page=0&size=20` | 分页查询 |
| GET | `/apis/{group}/{version}/{singular}/{name}` | 按名称查询单个资源 |
| GET | `/apis/{group}/{version}/{singular}/{name}/metadata/{metaName}` | 查询资源的元数据 |
| POST | `/apis/{group}/{version}/{plural}` | 创建资源 |
| PUT | `/apis/{group}/{version}/{singular}/{name}` | 更新资源 |
| PUT | `/apis/{group}/{version}/{singular}/{name}/metadata/{metaName}` | 更新资源的元数据 |
| DELETE | `/apis/{group}/{version}/{singular}/{name}` | 删除资源 |

## 自定义资源示例

下面是一个自定义资源的 Java 示例：

```java
package run.ikaros.api.core.bookmark;

import run.ikaros.api.custom.Custom;
import run.ikaros.api.custom.ReactiveCustomClient;
import run.ikaros.api.store.enums.BookmarkType;
import java.net.URL;

@Custom(group = "myapp.ikaros.run", version = "v1",
        kind = "Bookmark", singular = "bookmark", plural = "bookmarks")
public class Bookmark {
    private String name;
    private URL url;
    private BookmarkType type;
    private String description;
}
```

注册后自动生成的 API：

```bash
# 创建书签
POST /apis/myapp.ikaros.run/v1/bookmarks

# 获取所有书签
GET /apis/myapp.ikaros.run/v1/bookmarks

# 按名称获取书签
GET /apis/myapp.ikaros.run/v1/bookmark/my-favorite-site

# 更新书签
PUT /apis/myapp.ikaros.run/v1/bookmark/my-favorite-site

# 删除书签
DELETE /apis/myapp.ikaros.run/v1/bookmark/my-favorite-site
```

## 元数据系统

每个自定义资源都支持附加元数据（Key-Value 类型），可以用于扩展资源属性：

```bash
# 获取元数据
GET /apis/myapp.ikaros.run/v1/bookmark/my-favorite-site/metadata/tags

# 更新元数据
PUT /apis/myapp.ikaros.run/v1/bookmark/my-favorite-site/metadata/tags
请求体为: "[\"动画\",\"漫画\"]"
```

> ⚠️ 注意：PUT 更新元数据时，如果数据类型是字符串，必须加上英文双引号。正确：`"new value"`，错误：`new value`

## 开发自定义资源

1. 定义一个 POJO 类，标注 `@Custom` 注解
2. 实现响应的属性字段
3. 系统启动时会自动扫描并注册该资源
4. API 路由和 OpenAPI Schema 会自动生成

自定义资源系统通过 `CustomSchemeManager` 管理注册的 Scheme，通过 `ReactiveCustomClient` 进行数据的 CRUD 操作。

## 适用场景

- 扩展现有条目的自定义属性（如评分、标签组等）
- 添加插件专属的数据模型
- 存储用户自定义的配置和偏好
- 构建独立于核心功能的数据集合
