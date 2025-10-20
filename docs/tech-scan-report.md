# demojsp 技术扫描报告（初稿）

扫描结论（TL;DR）
- 仓库当前无源代码，处于“空仓库”状态，仅适合产出初始化建议与风险提示。
- 若目标是 JSP/Servlet 演示项目，建议直接选择 Jakarta（Tomcat 10.1+）与 JDK 17/21，避免 javax 与 jakarta 混用导致的兼容性问题。
- 构建推荐 Maven 3.9+；如需更简单的本地运行体验，建议 Spring Boot 3.x + tomcat-embed-jasper。

## 一、目录结构与职责（建议）

- 传统 WebApp（Maven）
  - src/main/java：核心业务代码（Servlet/Filter/Service/DAO）
  - src/main/resources：配置（logback.xml、i18n 等）
  - src/main/webapp：JSP/静态资源，WEB-INF/web.xml 可选
  - src/test/java：测试
  - pom.xml：构建脚本
- Spring Boot 方案
  - JSP 位于 src/main/webapp
  - 控制器与配置在 src/main/java

## 二、技术栈、构建与运行

- JDK：17 LTS（或 21 LTS）
- 容器：Tomcat 10.1+（Jakarta）；如历史项目需 javax.*，则使用 Tomcat 9（不推荐新项目）
- 构建：Maven 3.9+（或 Gradle 8+）
- 前端（可选）：Node.js 18+/20+，包管理器 pnpm/yarn/npm
- 运行：
  - 传统：mvn clean package -> war 部署至 Tomcat 或 mvn jetty:run
  - Boot：mvn spring-boot:run / java -jar target/*.jar

## 三、依赖与版本（参考清单）

- jakarta.servlet: jakarta.servlet-api 5.0.x/6.0.x（provided）
- jakarta.servlet.jsp: jakarta.servlet.jsp-api
- jakarta.servlet.jsp.jstl: jakarta.servlet.jsp.jstl-api（与实现）
- 日志：org.slf4j:slf4j-api 2.0.x + ch.qos.logback:logback-classic 1.5.x
- 测试：org.junit.jupiter:junit-jupiter 5.10.x

## 四、潜在安全/弃用风险

- log4j 1.x 已弃用且存在风险；log4j 2 必须 ≥ 2.17.1
- Struts 旧版本历史漏洞较多，不建议使用
- commons-collections 3.x 反序列化链风险，谨慎引入
- javax 与 jakarta 混用导致 ClassNotFound/NoSuchMethod/编译失败问题
- 建议在 CI 中接入 OWASP Dependency-Check、Maven Enforcer、Versions 插件

## 五、端点/页面与路由

- 当前无代码，无法列举。
- 传统 WebApp：从 web.xml 与 Servlet 注解提取；
- Spring MVC：扫描 @RequestMapping/@GetMapping 等注解生成清单。

## 六、本地运行与常见问题

- 原生 JSP/Servlet
  1) mvn -B archetype:generate -DgroupId=com.example -DartifactId=demojsp -DarchetypeArtifactId=maven-archetype-webapp -DarchetypeVersion=1.4 -DinteractiveMode=false
  2) 引入 jakarta.servlet-api、JSTL（Jakarta），统一到 Tomcat 10.1+
  3) mvn jetty:run 或打包后部署至 Tomcat
- Spring Boot + JSP
  1) 引入 spring-boot-starter-web、tomcat-embed-jasper、JSTL
  2) JSP 放在 src/main/webapp
  3) mvn spring-boot:run

常见问题排查
- JSP 编译错误：检查 jakarta/javax 是否混用；确认容器与依赖大版本一致
- JDK 不兼容：升级容器与依赖到支持的版本
- 静态资源 404：确认资源路径与映射
- 端口占用：修改 server.port 或容器端口

## 七、后续行动清单（建议优先级）

P0
- 初始化项目骨架（Maven WebApp 或 Spring Boot 3.x）
- 统一 Jakarta 生态，避免 javax/jakarta 混用
- 加入基础日志（Slf4j + Logback）与健康检查端点/页面

P1
- 引入测试基线（Junit 5），示例集成测试
- 质量与安全：Maven Enforcer、OWASP Dependency-Check、Versions 插件
- 文档化：README 更新为实测信息，补充端点/页面清单

P2
- Docker 化与本地一键运行脚本
- 前端构建链（如需）：Vite + pnpm
- CI（GitHub Actions）构建与安全扫描
