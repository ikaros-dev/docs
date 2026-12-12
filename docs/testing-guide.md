---
title: 测试指南
description: Ikaros 测试规范、测试类型和编写测试的最佳实践。
---

Ikaros 项目要求所有贡献者编写充分的测试。测试分为单元测试、集成测试和 E2E 测试。GitHub CI 会自动运行测试，未通过的 PR 不会被合并。

## 测试环境准备

### Docker 环境

部分集成测试使用 **Testcontainers**，需要本地有 Docker 运行环境：

- **Windows**: 安装 [Docker Desktop for Windows](https://docs.docker.com/desktop/install/windows-install/)
- **Mac**: 安装 [Docker Desktop for Mac](https://docs.docker.com/desktop/install/mac-install/)
- **Linux**: 安装 Docker Engine

### 数据库

测试用数据库也推荐通过 Docker 启动：

```shell
docker run -d \
  --name ikaros_test_db \
  -p 5432:5432 \
  -e POSTGRES_DB=ikaros_test \
  -e POSTGRES_USER=ikaros \
  -e POSTGRES_PASSWORD=openpostgresql \
  postgres:18.3-alpine
```

### 运行全部测试

```shell
# 运行全部测试（含集成测试）
./gradlew test

# 跳过测试（仅编译）
./gradlew build -x test
```

### 运行指定测试

```shell
# 运行指定类
./gradlew test --tests "run.ikaros.server.plugin.PluginPropertiesTest"

# 运行指定包下所有测试
./gradlew test --tests "run.ikaros.server.plugin.*"

# 运行匹配模式的测试
./gradlew test --tests "*Plugin*"
```

## 测试类型

### 单元测试

单元测试使用 **JUnit 5** + **Mockito**，配合 Reactor 的 `StepVerifier` 测试响应式代码。

**示例：Mockito 模拟依赖**

```java
package run.ikaros.server.theme;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.mockito.Mockito;
import reactor.core.publisher.Mono;
import reactor.test.StepVerifier;
import run.ikaros.api.core.setting.ConfigMap;
import run.ikaros.api.custom.ReactiveCustomClient;

class DefaultThemeServiceTest {

    private ReactiveCustomClient reactiveCustomClient;
    private DefaultThemeService defaultThemeService;

    @BeforeEach
    void setUp() {
        reactiveCustomClient = Mockito.mock(ReactiveCustomClient.class);
        defaultThemeService = new DefaultThemeService(reactiveCustomClient);
    }

    @Test
    void getCurrentTheme_whenThemeSet() {
        ConfigMap configMap = new ConfigMap();
        configMap.putDataItem("THEME_SELECT", "dark");
        when(reactiveCustomClient.findOne(any(), any()))
            .thenReturn(Mono.just(configMap));

        StepVerifier.create(defaultThemeService.getCurrentTheme())
            .expectNext("dark")
            .verifyComplete();
    }
}
```

**测试要点：**

- 使用 `@Test` 注解（JUnit 5）
- 使用 `Mockito.mock()` 模拟外部依赖
- 响应式方法使用 `StepVerifier` 验证
- 断言使用 AssertJ（`assertThat`）

### 集成测试

集成测试会启动 Spring Boot 应用上下文，验证组件之间的协作。

**示例：**

```java
package run.ikaros.server.plugin;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import reactor.test.StepVerifier;

@SpringBootTest
class PluginPropertiesTest {

    @Autowired
    private PluginProperties pluginProperties;

    @Test
    void testPluginPropertiesLoaded() {
        assertThat(pluginProperties).isNotNull();
    }
}
```

部分集成测试使用了 **Testcontainers**，需要 Docker 环境：
- `@Testcontainers` 注解声明
- `@Container` 定义容器实例
- 测试运行时会自动启动和销毁容器

### 工厂测试

对于 Plugin 相关的工厂类，有专门的基础测试：

```java
package run.ikaros.server.plugin;

class IkarosExtensionFactoryTest {
    // 验证扩展工厂能正确创建插件扩展实例
}
```

## 测试覆盖率

项目使用 **JaCoCo** 生成测试覆盖率报告：

```shell
# 生成覆盖率报告
./gradlew test jacocoTestReport
```

报告位置：`server/build/reports/jacoco/test/html/index.html`

## 测试规范

1. **测试类命名**：`{被测类名}Test`，放在与被测类相同的包路径下
2. **测试方法命名**：`{方法名}_{场景}`，如 `getCurrentTheme_whenThemeSet`
3. **AAA 模式**：Arrange（准备）→ Act（执行）→ Assert（断言）
4. **每个测试只测一个行为**，一个方法中只验证一个逻辑
5. **不依赖测试顺序**，每个测试应独立运行
6. **不依赖外部服务**（除非是集成测试），使用 Mock 隔离依赖
7. **时间相关测试**：避免依赖系统时间，使用固定时间或 Mock

## 工具类测试

纯工具类（如 `DateUtil`、`TimeTest`）测试示例：

```java
package run.ikaros.server.test;

import org.junit.jupiter.api.Test;
import static org.assertj.core.api.Assertions.assertThat;

class TimeTest {

    @Test
    void testTimeConversion() {
        // Arrange
        long input = 3600L;
        // Act
        String result = TimeUtil.format(input);
        // Assert
        assertThat(result).isEqualTo("1h 0m 0s");
    }
}
```
