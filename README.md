# Todo Backend (PostgreSQL + Spring Data JPA 版)

本项目是 Todo 应用的后端服务，采用了传统的 **Spring Boot + PostgreSQL + Spring Data JPA (Hibernate)** 架构。

该架构利用 JPA 强大的对象关系映射 (ORM) 能力，极大地简化了基础的 CRUD 操作，实现了“几乎不用写一行 SQL”的极速开发体验。这也是目前许多外企、DDD（领域驱动设计）团队以及追求快速交付项目的首选架构。

---

## 📂 项目目录结构说明

本项目遵循标准的分层架构。与 MyBatis 版本最大的区别在于**数据访问层 (Repository)** 的极简设计。

```text
src/main/
├── java/com/example/learn/
│   ├── Main.java                 # 【启动入口】Spring Boot 启动类。
│   │
│   ├── common/                   # 【通用模块】
│   │   └── Result.java           # -> 统一的 API 响应封装格式。
│   │
│   ├── controller/               # 【控制层/表现层】
│   │   ├── TodoController.java   # -> 接收 HTTP 请求，转交 Service 处理。
│   │   └── TodoMarkController.java 
│   │
│   ├── converter/                # 【JPA 转换器】
│   │   └── StringListConverter.java # -> 专门用于处理复杂对象（如 List）到数据库字段的序列化/反序列化。
│   │
│   ├── entity/                   # 【实体层/模型层】项目的核心核心！
│   │   ├── Todo.java             # -> 带有大量 @Entity, @Id, @Column, @OneToMany 注解。它不仅是对象，更是数据库表的物理映射。
│   │   ├── TodoMark.java         
│   │   └── TodoMarkRelation.java
│   │
│   ├── repository/               # 【数据访问层】JPA 的魔法所在。
│   │   ├── TodoRepository.java   # -> 仅仅是一个继承了 JpaRepository 的空接口！Spring 在底层自动生成了所有基础 SQL。
│   │   ├── TodoMarkRepository.java   
│   │   └── TodoMarkRelationRepository.java
│   │
│   └── service/                  # 【业务逻辑层】
│       ├── TodoService.java      
│       ├── TodoMarkService.java
│       │
│       └── impl/                 # 【业务实现层】
│           ├── TodoServiceImpl.java     # -> 调用 Repository 完成业务。
│           └── TodoMarkServiceImpl.java
│
└── resources/                    # 【资源配置目录】
    └── application.yml           # -> 核心配置。包含 PostgreSQL 数据库连接池。特别注意 jpa.hibernate.ddl-auto: update 配置，它允许 JPA 根据 Entity 自动建表和更新表结构。
```

---

## 🔄 核心数据流向示例 (与 MyBatis 版本的对比)

以 **“创建待办事项”** 为例：

1. **用户/前端**：发送 `POST /todos` 请求。
2. **Controller**：接收 JSON，Spring 自动将其转换为 `Todo` 实体对象。
3. **Service**：调用 `todoRepository.save(todo)`。
4. **Repository (接口)**：这是一个空接口，但 JPA (Hibernate) 会在运行时拦截这个 `save` 动作。
5. **JPA (底层)**：JPA 检查传入的 `Todo` 对象，发现它是一个 `@Entity`，然后**自动生成** `INSERT INTO todo (...) VALUES (...)` 的 PostgreSQL 语句。
6. **数据库执行**：PG 数据库保存成功，JPA 将数据库生成的自增 ID 塞回原来的 `Todo` 对象中。
7. **返回**：更新后的实体层层返回给前端。

*对比 MyBatis，这里完全省去了编写 XML 和 SQL 的步骤。*

---

## 🚀 快速启动指南

### 1. 准备数据库
确保本地已安装 PostgreSQL 数据库，并创建一个名为 `todo_db` 的空数据库。
您可以使用 Docker 快速启动：
```bash
docker run --name pg -e POSTGRES_PASSWORD=postgres_password -d -p 5432:5432 postgres
```

### 2. 检查配置
打开 `src/main/resources/application.yml`，核对连接信息：
```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/todo_db
    username: postgres
    password: postgres_password
```

### 3. 运行项目
直接在 IDE 中运行 `Main.java`，或使用 Maven 命令行：
```bash
mvn spring-boot:run
```
*注：得益于 JPA 的 `ddl-auto: update` 特性，您不需要手动执行任何建表脚本。启动时，Hibernate 会扫描您的 `@Entity` 类并在数据库中自动创建和更新对应的表结构。*

---

## 💡 架构特点与思考

- **极速开发 (优势)**：对于标准的单表增删改查，开发速度极快。你只需要定义好 Entity 并在 Repository 声明一个方法，其他全交给框架。
- **面向对象 (优势)**：开发者完全在用操作 Java 对象的心智模型来操作数据库，无需关注底层的 SQL 方言差异。
- **复杂查询的痛点 (劣势)**：一旦涉及到多表动态拼接查询，或者需要使用 PostgreSQL 的特有黑科技（如 `JSONB` 操作符 `->>`），JPA 的处理方式会变得极其别扭（需要写复杂的 Criteria API 或包含特异语法的 `@Query` 原生 SQL）。这也是为什么国内复杂互联网业务往往会转向 MyBatis 的原因。