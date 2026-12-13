---
title: 插件开发指南
description: Ikaros 插件开发教程，包含项目结构、配置文件和 API 扩展点。
---

Ikaros 基于 PF4J 插件框架构建，支持通过插件扩展功能。插件以 jar 包形式分发，可以在控制台中安装、启动、停止和卸载。

## 快速开始

### 项目结构

一个标准的 Ikaros 插件项目结构如下：

```
plugin-starter/
├── src/
│   └── main/
│       ├── java/
│       │   └── run/ikaros/plugin/starter/
│       │       ├── StarterPlugin.java       # 插件入口类
│       │       └── ...
│       └── resources/
│           └── plugin.yml                   # 插件配置文件
├── build.gradle 或 pom.xml
└── README.md
```

### plugin.yml 配置

插件根目录下需要 `plugin.yml` 文件来描述插件信息：

```yaml
# 插件唯一名称
name: plugin-starter
# 插件入口类（需继承 BasePlugin）
clazz: run.ikaros.plugin.starter.StarterPlugin
# 插件版本（遵循 semver 规范，如 1.0.0）
version: 1.0.0
# 兼容的核心版本（* 表示全部兼容）
requires: "*"
# 作者信息
author:
  name: Ikaros OSS Team
  website: https://github.com/ikaros-dev
# 插件 Logo URL
logo: https://github.com/ikaros-dev/ikaros/blob/master/assets/logo.png
# 项目主页
homepage: https://github.com/ikaros-dev/plugin-starter
# 显示名称
displayName: "PluginStarterDemo"
# 描述信息
description: "PluginStarterDemo"
# 开源协议
license: "AGPL-2.0"
```

### 插件入口类

插件入口类需继承 `BasePlugin`：

```java
package run.ikaros.plugin.starter;

import run.ikaros.api.plugin.BasePlugin;
import org.pf4j.PluginWrapper;

public class StarterPlugin extends BasePlugin {

    public StarterPlugin(PluginWrapper wrapper) {
        super(wrapper);
    }

    @Override
    public void start() {
        log.info("插件启动");
    }

    @Override
    public void stop() {
        log.info("插件停止");
    }
}
```

### 构建配置

使用 Gradle 构建插件：

```gradle
plugins {
    id 'java'
}

repositories {
    mavenCentral()
}

dependencies {
    // Ikaros API，provided 级别
    compileOnly 'run.ikaros:api:1.0.0'
}

jar {
    manifest {
        attributes(
            // 插件类路径前缀
            "Plugin-Class": "run.ikaros.plugin.starter.StarterPlugin",
            "Plugin-Id": "plugin-starter",
            "Plugin-Version": "1.0.0"
        )
    }
}
```

## 核心 API

### 扩展点（Extension Point）

Ikaros 提供了 `IkarosExtensionPoint` 接口，插件可以注册自定义扩展：

```java
import run.ikaros.api.plugin.IkarosExtensionPoint;

public class MyExtension implements IkarosExtensionPoint {
    // 实现扩展逻辑
}
```

### 插件事件

插件可以监听和发布事件：

```java
// 监听插件配置变更
@EventListener
public void onConfigChange(PluginConfigMapChangeEvent event) {
    // 处理配置变更
}

// 监听配置创建
@EventListener
public void onConfigCreate(PluginConfigMapCreateEvent event) {
    // 处理配置创建
}
```

相关事件：

| 事件类 | 说明 |
|--------|------|
| `PluginConfigMapChangeEvent` | 插件配置变更 |
| `PluginConfigMapCreateEvent` | 插件配置创建 |
| `PluginConfigMapUpdateEvent` | 插件配置更新 |
| `PluginAwareEvent` | 插件生命周期事件 |

### 自定义资源

通过 `@Custom` 注解可以在插件中定义自定义资源，系统会自动生成 RESTful API：

```java
import run.ikaros.api.custom.Custom;

@Custom(group = "myplugin.ikaros.run", version = "v1",
        kind = "Bookmark", singular = "bookmark", plural = "bookmarks")
public class Bookmark {
    @Name
    private String name;
    private String url;
    private String type;
}
```

具体参考：[自定义路由](./user-guide/custom-routes)。

### 配置表单

插件可以定义配置表单，使用 [FormKit Schema](https://formkit.com/essentials/schema) 格式：

```java
// 在 Plugin 模型中设置 configMapSchemas 字段
// 核心会读取插件目录下的 configMapSchemas 文本文件
```

配置文件内容示例（JSON Schema for FormKit）：

```json
[
  {
    "$formkit": "text",
    "name": "apiKey",
    "label": "API Key",
    "placeholder": "输入 API Key"
  },
  {
    "$formkit": "select",
    "name": "theme",
    "label": "主题",
    "options": [
      { "value": "light", "label": "浅色" },
      { "value": "dark", "label": "深色" }
    ]
  }
]
```

### 通知服务

插件可以使用通知服务发送邮件等通知：

```java
// 测试邮件发送
POST /api/v1/notify/mail/test
```

## 插件版本适配

插件版本需与 Ikaros 核心版本匹配：

- **插件 1.x.x** → 需要核心版本 >= 1.0.7
- **插件 0.3.x** → 只能在核心 0.3.x 上运行
- 插件的大版本和小版本需与核心保持一致

## 插件加载机制

Ikaros 使用 PF4J 作为插件框架，加载流程如下：

1. **扫描**：启动时扫描 `~/.ikaros/plugins/` 目录下的 jar 包
2. **发现**：读取 `plugin.yml` 解析插件描述
3. **加载**：使用 `IkarosJarPluginLoader` 加载插件类
4. **初始化**：创建插件专属的 Spring ApplicationContext
5. **启动**：调用插件的 `start()` 方法

开发模式下，可以通过配置指定开发插件目录，无需每次打包。

## 最佳实践

1. **最小依赖**：插件只依赖 `api` 模块，不依赖 `server` 内部实现
2. **独立配置**：使用 ConfigMap 存储插件配置，不要直接操作数据库
3. **事件驱动**：优先使用事件机制与核心通信，减少直接耦合
4. **错误处理**：插件启动失败不应影响核心运行
5. **资源清理**：在 `stop()` 方法中释放插件占用的资源
6. **版本兼容**：标明插件需要的核心版本范围，避免不兼容升级
