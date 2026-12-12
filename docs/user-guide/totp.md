---
title: 二步验证（TOTP）
description: 为您的 Ikaros 账号开启 TOTP 二步验证，提升账号安全性。
---

Ikaros 支持基于 TOTP（Time-based One-Time Password）的二步验证，可以在登录时额外要求输入一次性验证码，有效保护账号安全。

## 工作原理

1. 用户在手机上安装认证器 App（如 Google Authenticator、Microsoft Authenticator、Authy 等）
2. 在 Ikaros 控制台中生成密钥，用认证器 App 扫描二维码或手动输入密钥
3. 登录时先输入用户名密码，验证通过后再输入认证器 App 上显示的 6 位验证码
4. 验证码每 30 秒刷新一次

## 开启二步验证

### 1. 生成密钥

登录 Ikaros 控制台后，调用以下接口获取 TOTP 密钥和 URI：

```bash
POST /api/v1/security/auth/totp/setup
```

返回示例：

```json
{
  "secret": "JBSWY3DPEHPK3PXP",
  "otpAuthUri": "otpauth://totp/Ikaros:username?secret=JBSWY3DPEHPK3PXP&issuer=Ikaros"
}
```

### 2. 添加至认证器 App

- **Google Authenticator**: 打开 App → 添加 → 输入设置密钥 → 输入密钥 `JBSWY3DPEHPK3PXP` 或使用 otpauth URI 生成二维码扫描
- **Microsoft Authenticator**: 打开 App → 添加 → 其他账号 → 手动输入密钥
- **Authy**: 打开 App → 设置 → 添加账号 → 手动输入密钥

### 3. 验证并启用

在认证器 App 上获取 6 位验证码，调用以下接口验证并启用二步验证：

```bash
POST /api/v1/security/auth/totp/enable?code=123456
```

如果验证码正确，二步验证即启用成功。

## 使用二步验证登录

1. 先调用登录接口获取 JWT Token
2. 如果响应中 `totpRequired` 为 `true`，说明该账号开启了二步验证
3. 调用验证接口，传入临时 Token 和认证器 App 上显示的 6 位验证码：

```bash
POST /api/v1/security/auth/totp/validate
Content-Type: application/json

{
  "tempToken": "上一步获取的临时Token",
  "code": "123456"
}
```

4. 验证通过后返回正式 JWT Token，后续请求带上此 Token 即可

## 查询二步验证状态

```bash
GET /api/v1/security/auth/totp/status
```

返回：

```json
{
  "enabled": true
}
```

## 关闭二步验证

需要提供当前登录密码验证身份：

```bash
POST /api/v1/security/auth/totp/disable?password=your_password
```

## 注意事项

- **请务必在关闭二步验证前确保能正常登录**，否则可能被锁定在账号外
- 如果丢失了认证器 App，可以通过控制台其他管理员账号协助关闭二步验证
- 二步验证的密钥仅保存在服务端数据库中，建议在生成密钥后立即备份
- 同一账号可以在多个认证器 App 上同时配置（用同一密钥）
