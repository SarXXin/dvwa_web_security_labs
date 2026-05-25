# DVWA Web Security Labs

## 项目介绍

本项目基于 DVWA（Damn Vulnerable Web Application）搭建 Web 安全靶场环境，按照学习顺序完成多个常见 Web 基础漏洞的复现、抓包分析、Payload 测试和防御总结。

本项目整合了以下基础漏洞实验：

1. SQL Injection SQL 注入
2. XSS 跨站脚本攻击
3. CSRF 跨站请求伪造
4. File Upload 文件上传漏洞
5. Command Injection 命令执行漏洞
6. File Inclusion 文件包含漏洞

本项目主要用于 Web 安全基础学习、漏洞复现练习和个人 GitHub 项目展示。

---

## 技术栈

- Windows 11
- Docker Desktop
- DVWA
- Burp Suite Community Edition
- Google Chrome / Burp 内置浏览器
- MySQL / MariaDB
- Git / GitHub

---

## 实验环境

| 组件 | 说明 |
|---|---|
| 操作系统 | Windows 11 |
| 靶场环境 | DVWA |
| 容器环境 | Docker Desktop |
| 抓包工具 | Burp Suite Community Edition |
| 浏览器 | Google Chrome / Burp 内置浏览器 |
| 数据库 | MySQL / MariaDB |
| 安全等级 | Low / Medium |

---

## 项目结构

```text
dvwa_web_security_labs/
│
├── README.md
├── payloads/
│   └── dvwa_payloads.txt
├── reports/
│   └── dvwa_basic_vulnerabilities_report.md
└── screenshots/
    ├── 01_sql_injection/
    ├── 02_xss/
    ├── 03_csrf/
    ├── 04_file_upload/
    ├── 05_command_injection/
    └── 06_file_inclusion/
```

---

## DVWA 环境启动

进入 DVWA 项目目录后执行：

```bash
docker compose up -d
```

浏览器访问：

```text
http://localhost:4280
```

默认账号：

```text
admin
```

默认密码：

```text
password
```

如果之前实验中修改过密码，可以使用当前密码登录，或者进入 DVWA 的 Setup / Reset DB 页面重置数据库。

---

# 1. SQL Injection SQL 注入

## 漏洞说明

SQL Injection 是由于后端将用户输入直接拼接进 SQL 语句中，导致攻击者可以改变 SQL 查询逻辑，从而读取、枚举或修改数据库内容。

## 实验内容

本实验完成了：

- 正常 ID 查询；
- Burp Suite 抓包分析；
- ORDER BY 判断字段数；
- UNION SELECT 联合查询；
- database()、version() 信息枚举；
- users 表用户名和密码哈希提取。

## 关键截图

![DVWA Setup](screenshots/01_sql_injection/dvwa_setup.png)

![Burp Intercept Request](screenshots/01_sql_injection/burp_intercept_request.png)

![Union Select Success](screenshots/01_sql_injection/union_select_success.png)

![Database Information Enumeration](screenshots/01_sql_injection/database_information_enumeration.png)

![SQL Injection Password Extraction](screenshots/01_sql_injection/sql_injection_password_extraction.png)

---

# 2. XSS 跨站脚本攻击

## 漏洞说明

XSS 是由于网站没有正确处理用户输入和页面输出，导致攻击者注入的 JavaScript 被浏览器执行。

本实验包含：

- Reflected XSS
- Stored XSS
- DOM XSS
- XSS 过滤与绕过

## 实验内容

本实验完成了：

- 使用 `<script>alert(1)</script>` 验证反射型 XSS；
- 使用 `<img src=1 onerror=alert(1)>` 验证存储型 XSS；
- 观察 Stored XSS 的持久化效果；
- 测试 DOM XSS；
- 分析简单过滤规则并进行基础绕过。

## 关键截图

![XSS Reflected Page](screenshots/02_xss/xss_reflected_page.png)

![XSS Reflected Alert](screenshots/02_xss/xss_reflected_alert.png)

![Burp XSS Request](screenshots/02_xss/burp_xss_request.png)

![Stored XSS Page](screenshots/02_xss/stored_xss_page.png)

![Stored XSS Alert](screenshots/02_xss/stored_xss_alert.png)

![Stored XSS Persistent](screenshots/02_xss/stored_xss_persistent.png)

![DOM XSS Page](screenshots/02_xss/dom_xss_page.png)

![DOM XSS Alert](screenshots/02_xss/dom_xss_alert.png)

![XSS Bypass Success](screenshots/02_xss/xss_bypass_success.png)

---

# 3. CSRF 跨站请求伪造

## 漏洞说明

CSRF 是攻击者诱导已登录用户访问恶意页面，使用户浏览器在携带 Cookie 的情况下向目标网站发起敏感请求。

## 实验内容

本实验完成了：

- 正常修改密码请求抓包；
- 分析 `password_new`、`password_conf` 参数；
- 构造 `csrf_attack.html`；
- 使用 JavaScript 自动触发修改密码请求；
- 理解 CSRF 利用的是用户登录态。

## 关键截图

![CSRF Page](screenshots/03_csrf/csrf_page.png)

![Burp CSRF Request](screenshots/03_csrf/burp_csrf_request.png)

![CSRF Attack HTML](screenshots/03_csrf/csrf_attack_html.png)

![CSRF Auto Trigger Request](screenshots/03_csrf/csrf_auto_trigger_request.png)

---

# 4. File Upload 文件上传漏洞

## 漏洞说明

文件上传漏洞是由于服务端没有严格校验上传文件类型、文件内容和执行权限，导致攻击者可以上传可执行脚本文件。

## 实验内容

本实验完成了：

- 正常图片上传；
- Burp 抓取 multipart/form-data 上传请求；
- Low 等级下上传 PHP 测试文件；
- 访问上传后的 PHP 文件并执行；
- Medium 等级下直接上传 PHP 被拦截；
- 修改 Content-Type 为 image/jpeg 绕过 MIME 类型检测。

## 关键截图

![File Upload Page](screenshots/04_file_upload/file_upload_page.png)

![Normal Image Upload](screenshots/04_file_upload/normal_image_upload.png)

![Burp Upload Request](screenshots/04_file_upload/burp_upload_request.png)

![Uploaded PHP Execution](screenshots/04_file_upload/uploaded_php_execution.png)

![Medium Upload Block](screenshots/04_file_upload/medium_upload_block.png)

![Burp Medium Upload Bypass](screenshots/04_file_upload/burp_medium_upload_bypass.png)

![Medium PHP Execution](screenshots/04_file_upload/medium_php_execution.png)

---

# 5. Command Injection 命令执行漏洞

## 漏洞说明

命令执行漏洞是由于后端将用户输入直接拼接进系统命令中执行，导致攻击者可以执行额外系统命令。

## 实验内容

本实验完成了：

- 正常 ping 测试；
- Burp 抓取命令执行请求；
- 使用 `; whoami` 验证命令执行；
- 使用 `pwd`、`id`、`uname -a` 查看执行环境；
- Medium 等级下观察过滤效果；
- 使用管道符 `| whoami` 进行基础绕过。

## 关键截图

![Command Injection Page](screenshots/05_command_injection/command_injection_page.png)

![Normal Ping Result](screenshots/05_command_injection/normal_ping_result.png)

![Burp Command Request](screenshots/05_command_injection/burp_command_request.png)

![Command Whoami Success](screenshots/05_command_injection/command_whoami_success.png)

![Command ID Success](screenshots/05_command_injection/command_id_success.png)

![Medium Command Block](screenshots/05_command_injection/medium_command_block.png)

![Medium Bypass Success](screenshots/05_command_injection/medium_bypass_success.png)

---

# 6. File Inclusion 文件包含漏洞

## 漏洞说明

文件包含漏洞是由于后端根据用户传入的参数加载文件，但没有严格限制文件路径，导致攻击者可以通过路径穿越读取服务器本地文件。

## 实验内容

本实验完成了：

- 正常包含 `file1.php`；
- 分析 URL 中的 `page` 参数；
- 使用路径穿越读取 `/etc/passwd`；
- Burp 抓取 LFI 请求；
- Medium 等级下普通路径穿越被拦截；
- 使用 `....//` 路径变形绕过简单过滤。

## 关键截图

![File Inclusion Page](screenshots/06_file_inclusion/file_inclusion_page.png)

![Normal File Include](screenshots/06_file_inclusion/normal_file_include.png)

![LFI Passwd Success](screenshots/06_file_inclusion/lfi_passwd_success.png)

![Burp LFI Request](screenshots/06_file_inclusion/burp_lfi_request.png)

![Medium LFI Block](screenshots/06_file_inclusion/medium_lfi_block.png)

![Medium LFI Bypass Success](screenshots/06_file_inclusion/medium_lfi_bypass_success.png)

---

# 学习总结

通过本项目，完成了 DVWA 中多个基础 Web 漏洞的复现与分析，掌握了：

- DVWA 靶场环境使用；
- Burp Suite 抓包与 Repeater 请求重放；
- SQL 注入基础测试流程；
- XSS 三种常见类型；
- CSRF 请求伪造原理；
- 文件上传漏洞与 Content-Type 绕过；
- 命令执行漏洞与连接符绕过；
- 文件包含漏洞与路径穿越；
- 常见 Web 漏洞的防御思路。

---

## 详细报告

完整实验过程、漏洞原理、Payload 分析和防御建议见：

```text
reports/dvwa_basic_vulnerabilities_report.md
```

Payload 汇总见：

```text
payloads/dvwa_payloads.txt
```

---

## 免责声明

本项目仅用于 Web 安全学习、漏洞复现和安全研究，所有实验均在本地 DVWA 靶场环境中完成，禁止用于任何未授权目标。