# Tlias 教务管理系统（后端 + 前端）

基于 Spring Boot 的教务管理系统，覆盖部门、员工、班级、学员管理与统计报表，包含 JWT 登录鉴权、AOP 操作日志、阿里云 OSS 文件上传等功能。后端按 Maven 多模块拆分，前端为 Vue3 + Element Plus。

## 技术栈

- 后端：Java 17、Spring Boot 3.2、MyBatis、MySQL 8、JWT（jjwt）、PageHelper、阿里云 OSS SDK、Lombok
- 前端：Vue 3、Vue Router、Element Plus、Axios、ECharts、Vite

## 模块结构

```
tlias-parent            # 父工程：聚合子模块，统一依赖与版本管理
├── tlias-pojo          # 实体类与 DTO：Dept、Emp、Clazz、Student、Result、PageResult 等
├── tlias-utils         # 工具类：JwtUtils、AliyunOSSOperator、CurrentHolder
└── tlias-web-management# Web 层：Controller、Service、Mapper、AOP、拦截器、异常处理
frontend                # 前端工程（Vue3 + Element Plus + ECharts）
sql/tlias.sql          # 建库建表脚本与演示数据
```

## 主要功能

- **登录鉴权**：登录成功签发 JWT；拦截器从请求头解析并校验令牌，未登录或令牌失效统一返回 401；以 ThreadLocal 承载当前登录人 ID，请求结束后 `remove()` 释放。
- **操作日志**：自定义 `@Log` 注解 + AOP 环绕通知，记录操作人、操作时间、类名、方法名、入参、返回值与耗时并落库。
- **部门 / 员工 / 班级 / 学员管理**：增删改查、批量操作、多条件分页（PageHelper）。
- **多条件分页查询**：员工列表支持「姓名 + 性别 + 入职日期区间」组合查询，`sql/tlias.sql` 中为 `emp` 表建立了 `(name, entry_date)` 联合索引。
- **文件上传**：阿里云 OSS SDK 封装上传接口，员工头像等静态资源直传对象存储并回显。
- **统计报表**：岗位人数、性别分布、学员学历、班级规模等报表接口，前端使用 ECharts 展示。
- **统一响应与全局异常**：`Result` / `PageResult` 统一响应封装，`GlobalExceptionHandler` 统一处理业务异常与其他异常。

## 快速开始

### 1. 准备数据库

在本地 MySQL 中执行脚本（会创建 `tlias` 库、表结构与演示数据）：

```bash
mysql -uroot -p < sql/tlias.sql
```

### 2. 配置后端

修改 `tlias-web-management/src/main/resources/application.yml` 中的数据库连接信息（用户名、密码）。

OSS 上传依赖阿里云访问凭证，通过环境变量注入，不要写进代码：

```bash
# Windows PowerShell
$env:OSS_ACCESS_KEY_ID="你的AccessKeyId"
$env:OSS_ACCESS_KEY_SECRET="你的AccessKeySecret"

# Linux / macOS
export OSS_ACCESS_KEY_ID=你的AccessKeyId
export OSS_ACCESS_KEY_SECRET=你的AccessKeySecret
```

`aliyun.oss.endpoint` 与 `bucketName` 按你的桶信息修改。没有 OSS 配置时，其余接口仍可正常使用。

### 3. 启动后端

在仓库根目录执行：

```bash
mvn spring-boot:run -pl tlias-web-management -am
```

或使用 IDE 打开 `tlias-parent/pom.xml`，运行 `TliasWebManagementApplication`。后端默认端口 `8080`。

### 4. 启动前端

```bash
cd frontend
npm install
npm run dev
```

开发服务器通过 Vite 代理把 `/api` 转发到 `http://localhost:8080`。演示账号：`linchong` / `123456`（见 `emp` 表数据）。

## 接口示例

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/login` | 登录，返回 JWT |
| GET | `/emps` | 员工分页查询（page、pageSize、name、gender、begin、end） |
| POST | `/emps` | 新增员工 |
| PUT | `/emps` | 修改员工 |
| DELETE | `/emps/{ids}` | 批量删除员工 |
| GET | `/depts` | 部门列表 |
| GET | `/report/empJobData` 等 | 员工岗位 / 性别、学员学历 / 班级规模统计报表 |
| POST | `/upload` | 文件上传至 OSS |
