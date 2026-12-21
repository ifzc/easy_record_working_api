# 易记工 API

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

[易记工 Web](https://github.com/ifzc/easy_record_working) 的 ASP.NET Core 8 后端。按租户管理员工、项目和出勤记录，支持批量记工、按月汇总、Excel 导入与导出。使用 SqlSugar 访问 MySQL，使用 JWT 做身份认证，使用 ClosedXML 生成工作簿。

[开发库建表参考](./INITDB.md) · [接口实现](./Controllers) · [数据模型](./Models) · [前端仓库](https://github.com/ifzc/easy_record_working)

## 在本地启动

准备 .NET 8 SDK 和一个独立的 MySQL 开发库。以下命令从仓库根目录执行。

### 1. 配置数据库与 JWT

将 [appsettings.Development.json.example](./appsettings.Development.json.example) 复制为 `appsettings.Development.json`。PowerShell 用户可在文件不存在时运行以下命令。

```powershell
Copy-Item ./appsettings.Development.json.example ./appsettings.Development.json
```

| 配置项 | 环境变量 | 用途 |
| --- | --- | --- |
| `ConnectionStrings:Default` | `ConnectionStrings__Default` | 指向开发库的 MySQL 连接串 |
| `Jwt:Key` | `Jwt__Key` | 独立生成的随机签名密钥，至少 32 字节 |
| `Jwt:Issuer` | `Jwt__Issuer` | 令牌签发方 |
| `Jwt:Audience` | `Jwt__Audience` | 令牌接收方 |
| `Jwt:ExpiresMinutes` | `Jwt__ExpiresMinutes` | 有效期，示例配置为 720 分钟 |

开发配置文件已被 Git 与 Docker 构建上下文忽略。请勿将密码、密钥或令牌写进受版本控制的文件。

### 2. 准备数据表

[启动代码](./Program.cs) 只注册数据库连接，启动时不会自动建表。新建空库请按 [INITDB.md](./INITDB.md) 准备五张表。如已有兼容的开发库，请先核对字段，不要重复建表。

### 3. 启动服务

```sh
dotnet build EasyRecordWorkingApi.csproj
dotnet run --project EasyRecordWorkingApi.csproj --launch-profile http
```

打开 [Swagger UI](http://localhost:5000/swagger) 或 [OpenAPI JSON](http://localhost:5000/swagger/v1/swagger.json)。[http 启动配置](./Properties/launchSettings.json) 使用 Development 环境，Swagger 仅在该环境中启用。能打开 Swagger 说明应用已启动，数据库读写需通过业务接口另行验证。

## 第一次联调

1. 在自己的开发库上调用 `POST /api/auth/register`，填写测试用 `account` 和 `password`。注册会创建租户和用户。已有账号可调用 `POST /api/auth/login`。
2. 从成功响应的 `data.token` 取出 JWT。Swagger 的 **Authorize** 输入框使用令牌本身，直接发 HTTP 请求时使用 `Authorization: Bearer <token>`。
3. 请求 `GET /api/auth/me`，核对当前用户和租户。再创建一名员工和一个项目，记录返回的 ID。
4. 提交测试工时，按日期查询明细，再按月份核对汇总。前端的 `NEXT_PUBLIC_API_BASE` 应设置为 `http://localhost:5000`，路径已包含 `/api`。

## 常用接口

JSON 字段使用 `snake_case`。列表、日期范围和导出参数以 Swagger 为准。

| 任务 | 方法与路径 |
| --- | --- |
| 创建员工、创建项目 | `POST /api/employees`、`POST /api/projects` |
| 下载员工模板、导入员工 | `GET /api/employees/import-template`、`POST /api/employees/import` |
| 单笔、批量记工 | `POST /api/time-entries`、`POST /api/time-entries/batch` |
| 每日明细 | `GET /api/time-entries?date=2026-04-09` |
| 月度总览 | `GET /api/time-entries/summary?month=2026-04` |
| 导出 Excel | `GET /api/employees/export`、`GET /api/projects/export`、`GET /api/time-entries/export` |

[记工明细](./Controllers/TimeEntriesController.cs) 中的工数按 `normal_hours / 8 + overtime_hours / 6` 计算。例如常规班次 8 小时、加班 3 小时，对应 11 小时、1.5 个工。

## Docker

先在仓库之外创建仅供本机使用的环境变量文件 `../easy-record-api.env`，按上表每行写入一项 `变量名=值`。数据库地址必须能从容器内访问，容器内的 `127.0.0.1` 指向容器自身。

```sh
docker build -t easy-record-api:local .
docker run --rm -p 127.0.0.1:5000:8080 --env-file ../easy-record-api.env easy-record-api:local
```

[Dockerfile](./Dockerfile) 默认使用 Production 环境，监听容器的 8080 端口。使用上述映射时，宿主机 5000 端口须空闲，访问 `/swagger` 返回 404 属于预期行为。

## 参与贡献

接口改动请附最小请求、预期响应及验证方式。涉及工数或 Excel 时，请使用虚构的员工、项目和工时数据。修改实体后，请同步检查开发库示例和前端字段。

## 开源协议

本项目代码采用 [MIT 许可证](./LICENSE)。
