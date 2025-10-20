# demojsp 项目概览与技术扫描报告（初稿）

本仓库当前不包含任何业务代码（仅有 .git 目录）。以下为基于“demojsp”为主题的 JSP/Servlet 演示项目的快速技术扫描结果与落地建议，旨在为后续初始化与演进提供参考。

— 若后续提交了实际代码，请以本 README 为检查清单，逐项更新为实测信息 —

## 1) 目录结构与主要模块职责（建议方案）

建议采用标准 Java Web 项目结构（优先 Maven），或直接使用 Spring Boot 3.x + Tomcat（Jakarta 命名空间）以简化运行与部署。

A. 传统 Servlet/JSP（Maven WebApp）

- /src
  - /main
    - /java               应用代码（Servlet、Filter、Service、DAO 等）
    - /resources          配置文件（logback.xml、应用配置、国际化资源等）
    - /webapp             Web 内容根目录
      - /WEB-INF
        - web.xml         Web 应用描述（非 Spring 场景或部分配置仍需）
      - *.jsp             视图层 JSP 页面
      - /assets           静态资源（css/js/img）
  - /test
    - /java               单元/集成测试
- pom.xml                 Maven 构建描述
- .gitignore              忽略规则
- docs/                   文档、技术扫描报告

B. Spring Boot 3.x + JSP（内嵌 Tomcat）

- /src/main/java          应用与控制器（@Controller/@RestController）
- /src/main/resources     配置与模板资源
- /src/main/webapp        JSP 视图（需引入 tomcat-embed-jasper）
- pom.xml 或 build.gradle 构建脚本

备注：Jakarta EE 9+ 将 javax.* 迁移为 jakarta.* 命名空间。新项目建议直接使用 Jakarta 生态（Tomcat 10.1+、Servlet 5.0+）。

## 2) 技术栈、构建/运行方式（建议）

- 语言/运行时：JDK 17 LTS（或 21 LTS）。
- 构建工具：Maven 3.9+（或 Gradle 8+）。
- 应用容器：
  - Jakarta 方案：Tomcat 10.1+（jakarta.*），Servlet 5.0，JSP 3.0。
  - 兼容历史 javax.* 方案：Tomcat 9（Servlet 4.0，JSP 2.3），但不建议新开项目采用。
- 依赖管理：Maven Central。
- 前端（可选）：Node.js 18+/20+，包管理器（pnpm/yarn/npm），用于打包前端资源（Vite/Webpack）。
- 运行方式：
  - 传统 WebApp：mvn clean package 生成 war，部署到 Tomcat；或使用 Jetty/Tomcat 插件本地运行。
  - Spring Boot：mvn spring-boot:run 或 java -jar target/*.jar。

## 3) 依赖与版本（示例与风险提示）

仓库暂无代码，以下为典型 JSP 项目依赖建议与安全/弃用风险提示：

- Servlet API（Jakarta）
  - groupId: jakarta.servlet, artifactId: jakarta.servlet-api, version: 5.0.x/6.0.x（scope: provided）。
- JSP & JSTL（Jakarta）
  - jakarta.servlet.jsp: jakarta.servlet.jsp-api
  - jakarta.servlet.jsp.jstl: jakarta.servlet.jsp.jstl-api（及实现）
- 日志
  - slf4j-api 2.0.x + logback-classic 1.5.x（避免 log4j 1.x；log4j 2 请使用 ≥ 2.17.x）。
- 测试
  - junit-jupiter 5.10.x。

常见风险与注意：

- 命名空间不一致：jakarta.* 与 javax.* 混用会导致编译/运行错误（如 JSP 编译失败）。请在容器版本、依赖版本上保持一致。
- 旧框架风险：
  - Struts 旧版本存在多起严重漏洞，避免新项目使用。
  - log4j 1.x 已弃用且有已知风险；log4j 2 必须使用修复后的版本（≥ 2.17.1）。
  - commons-collections 3.x 等历史库有反序列化风险，谨慎引入并限制反序列化使用面。
- 建议引入：
  - OWASP Dependency-Check 或 Maven Versions/Enforcer 插件做依赖审计与版本约束。

## 4) 主要端点/页面与路由（当前无代码）

- 当前仓库为空，无法提取路由。后续可通过以下方式自动列出：
  - 传统 WebApp：解析 web.xml、Servlet/Filter 映射、JSP 访问路径。
  - Spring MVC：扫描 @RequestMapping/@GetMapping/@PostMapping 等注解。
- 建议在 docs/ 路由文档中维护端点清单与参数说明，或在构建时生成 API 列表。

## 5) 本地运行步骤（建议流程）

A. 初始化为 Maven WebApp（传统 JSP/Servlet）

1) 生成骨架（示例命令，供参考）：
   mvn -B archetype:generate \
     -DgroupId=com.example \
     -DartifactId=demojsp \
     -DarchetypeArtifactId=maven-archetype-webapp \
     -DarchetypeVersion=1.4 \
     -DinteractiveMode=false

2) 选择容器与依赖（Jakarta）：
   - 引入 jakarta.servlet-api（scope: provided）与 JSTL（Jakarta）。
   - 使用 Tomcat 10.1+ 部署 war，或使用 Jetty/Tomcat 插件本地运行：
     - Jetty 插件：mvn jetty:run

B. 初始化为 Spring Boot 3.x + JSP

1) 依赖：spring-boot-starter-web、tomcat-embed-jasper、jakarta.servlet.jsp.jstl。
2) 目录：在 src/main/webapp/ 放置 JSP；控制器返回视图名。
3) 运行：mvn spring-boot:run 或 java -jar target/*.jar。

常见问题与排查：

- JSP 编译失败：多为 jakarta/javax 依赖与容器不匹配，统一为 Jakarta 或统一为 javax。
- JDK 版本不兼容：Tomcat 版本过旧导致运行失败，升级到与 JDK 兼容的版本。
- 静态资源路径：确保资源位于 webapp 或配置了静态资源映射。
- 端口占用：修改 server.port（Spring Boot）或容器端口配置。

## 6) 后续改进清单（Roadmap）

- 初始化项目骨架（Maven WebApp 或 Spring Boot 3.x）。
- 统一 Jakarta 命名空间与容器版本；补齐 JSP/JSTL 依赖。
- 接入日志（Slf4j + Logback），添加基础日志配置。
- 建立示例页面与基本路由（首页、健康检查、表单示例）。
- 引入单元测试与简单集成测试（Junit 5、MockMvc/RestAssured）。
- 质量保障：
  - Maven Enforcer、Spotless/Checkstyle，OWASP Dependency-Check。
- 文档化：
  - 在 docs/ 中维护架构图、端点清单、运行与部署文档。
- DevOps：
  - Dockerfile 与本地容器化运行；后续可加 CI（GitHub Actions）执行构建与安全扫描。

---

状态说明：当前仓库为空，以上内容为“初始技术方案与风险提示”。当代码落库后，请补充：
- 实际的目录结构截图或树形列表
- 实际依赖列表（mvn dependency:tree / gradle dependencies）
- 已实现端点/页面与路由说明
- 可复现的本地启动步骤（含命令与环境变量）
