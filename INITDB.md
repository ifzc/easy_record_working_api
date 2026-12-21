# MySQL 开发库建表参考

这份示例根据 [Models](./Models) 的实体和 [Program.cs](./Program.cs) 的列名映射整理，供新建的空白开发库使用。仓库没有提供生产库迁移历史。请勿在已有业务库上直接执行以下脚本。

## 使用前

1. 创建空的 MySQL 开发库，使用 `utf8mb4` 字符集，并在数据库工具中确认选中的库名。
2. 检查下列类型是否与本地驱动设置一致。示例将 `Guid` 存为 `CHAR(36)`，将 `DateTime` 存为 `DATETIME(6)`，工作日期和项目计划日期只存年月日。
3. 使用开发库的建表账号执行下列定义。代码采用应用层生成的 ID 和时间戳，注册接口负责创建初始租户和用户，无需预置账号。

## 五张业务表

所有表继承 [BaseEntity](./Models/BaseEntity.cs) 的主键、创建时间、更新时间和删除标志。除租户表外，其余表还包含 [TenantEntity](./Models/TenantEntity.cs) 的 `tenant_id`。以下索引为本地开发建议。

```sql
CREATE TABLE tenants (
  id CHAR(36) NOT NULL PRIMARY KEY,
  code VARCHAR(50) NOT NULL,
  name VARCHAR(100) NOT NULL,
  status VARCHAR(20) NOT NULL DEFAULT 'active',
  created_at DATETIME(6) NOT NULL,
  updated_at DATETIME(6) NOT NULL,
  deleted BOOLEAN NOT NULL DEFAULT FALSE,
  UNIQUE KEY uk_tenants_code (code)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE users (
  id CHAR(36) NOT NULL PRIMARY KEY,
  tenant_id CHAR(36) NOT NULL,
  account VARCHAR(100) NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  display_name VARCHAR(100) NULL,
  `role` VARCHAR(20) NOT NULL DEFAULT 'member',
  status VARCHAR(20) NOT NULL DEFAULT 'active',
  created_at DATETIME(6) NOT NULL,
  updated_at DATETIME(6) NOT NULL,
  deleted BOOLEAN NOT NULL DEFAULT FALSE,
  KEY idx_users_account (account),
  KEY idx_users_tenant (tenant_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE employees (
  id CHAR(36) NOT NULL PRIMARY KEY,
  tenant_id CHAR(36) NOT NULL,
  name VARCHAR(50) NOT NULL,
  `type` VARCHAR(10) NOT NULL,
  work_type VARCHAR(50) NULL,
  phone VARCHAR(20) NULL,
  id_card_number VARCHAR(30) NULL,
  remark VARCHAR(200) NULL,
  tags TEXT NULL,
  created_at DATETIME(6) NOT NULL,
  updated_at DATETIME(6) NOT NULL,
  deleted BOOLEAN NOT NULL DEFAULT FALSE,
  KEY idx_employees_tenant (tenant_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE projects (
  id CHAR(36) NOT NULL PRIMARY KEY,
  tenant_id CHAR(36) NOT NULL,
  name VARCHAR(100) NOT NULL,
  code VARCHAR(50) NULL,
  status VARCHAR(20) NOT NULL DEFAULT 'active',
  planned_start_date DATE NULL,
  planned_end_date DATE NULL,
  remark VARCHAR(500) NULL,
  created_at DATETIME(6) NOT NULL,
  updated_at DATETIME(6) NOT NULL,
  deleted BOOLEAN NOT NULL DEFAULT FALSE,
  KEY idx_projects_tenant (tenant_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE time_entries (
  id CHAR(36) NOT NULL PRIMARY KEY,
  tenant_id CHAR(36) NOT NULL,
  employee_id CHAR(36) NOT NULL,
  project_id CHAR(36) NULL,
  work_date DATE NOT NULL,
  normal_hours DECIMAL(5,2) NOT NULL DEFAULT 8,
  overtime_hours DECIMAL(5,2) NOT NULL DEFAULT 0,
  remark VARCHAR(200) NULL,
  created_at DATETIME(6) NOT NULL,
  updated_at DATETIME(6) NOT NULL,
  deleted BOOLEAN NOT NULL DEFAULT FALSE,
  KEY idx_entries_tenant_date (tenant_id, work_date),
  KEY idx_entries_tenant_employee (tenant_id, employee_id),
  KEY idx_entries_tenant_project (tenant_id, project_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

## 验证

回到 [README](./README.md) 启动 API。先用注册和当前用户接口检查 `tenants`、`users` 的读写，再通过员工、项目和记工接口验证其余三张表。若遇到列名不匹配，请核对实体的继承字段与 `snake_case` 映射。
