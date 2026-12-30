# SECURITY.md
## 安全策略

## 支持的版本
仅对**当前受支持版本**接受安全漏洞报告；低于受支持版本的旧版本不再接收安全更新，请优先拉取最新版本后再反馈问题。

| 版本 | 支持状态 |
| :--- | :--- |
| 7.0.0_261121_01Next | ✅ 支持：欢迎提交安全漏洞 |
| 版本 < 7.0.0_261121_01Next | ❌ 已停止支持，请先升级至最新版 |

> 如果你 Fork 的是不受支持的旧版本，即便存在漏洞，我们也不会单独为该旧版本发布补丁，建议尽早升级。

## 如何报告安全漏洞
请不要把安全漏洞提交到公开 Issue、论坛、社群，避免漏洞细节公开泄露。

通过邮件私下联系我们：
📧 admin@gybc.top

邮件请包含以下信息，方便快速定位问题：
1. 漏洞类型、复现步骤、最小可复现样例（POC）
2. 受影响版本、运行环境（系统、部署方式等）
3. 潜在危害影响范围
4. 建议修复方案（可选）

## 漏洞处理流程
1. 收到报告后，我们会在 **2天内** 进行首次确认回复；
2. 我们评估漏洞严重等级，开发修复补丁；
3. 补丁发布后，我们会同步告知报告者；
4. 经确认修复完成后，可协商决定是否公开漏洞详情（CVE）。

## 范围说明
✅ 接受：本仓库代码本身存在的安全缺陷（命令执行、注入、权限绕过、敏感信息泄露等）
❌ 不受理：
- 第三方依赖自身漏洞，请直接上报对应开源项目
- 纯配置错误、使用姿势问题，不属于代码层安全漏洞
- 非安全风险的功能bug

## 致谢
对于经确认的有效安全漏洞报告者，我们将在公开漏洞说明中进行致谢。



---
# SECURITY.md
## Security Policy

## Supported Versions
Security vulnerability reports are accepted only for **currently supported versions**. Older versions that are no longer supported do not receive security updates; please ensure you are using the latest version before reporting any issues.

| Version | Support Status |
| :--- | :--- |
| 7.0.0_261121_01Next | ✅ Supported: Security vulnerability reports are welcome |
| Versions < 7.0.0_261121_01Next | ❌ No longer supported; please upgrade to the latest version |

> If you have forked an older, unsupported version, we will not provide individual patches for it, even if a vulnerability exists. We strongly recommend upgrading as soon as possible.

## How to Report Security Vulnerabilities
Please do not submit security vulnerabilities via public issues, forums, or community channels, as this could lead to the public disclosure of sensitive details.

Please contact us privately via email:
📧 admin@gybc.top

To help us identify and address the issue quickly, please include the following information in your email:
1. Type of vulnerability, steps to reproduce, and a minimal proof-of-concept (POC).
2. Affected version(s) and operating environment (e.g., operating system, deployment method).
3. Potential impact and scope of the vulnerability.
4. Suggested fix (optional).

## Vulnerability Handling Process
1. Upon receiving a report, we will provide an initial acknowledgment within **2 days**.
2. We will assess the severity of the vulnerability and develop a patch.
3. Once the patch is released, we will notify the reporter.
4. After the fix is ​​confirmed, we can discuss whether to publicly disclose the vulnerability details (e.g., via a CVE). ## Scope
✅ In Scope: Security vulnerabilities inherent in the code of this repository (e.g., command execution, injection, privilege bypass, sensitive information leakage, etc.)
❌ Out of Scope:
- Vulnerabilities in third-party dependencies (please report these directly to the respective open-source projects)
- Configuration errors or issues arising from improper usage (these are not considered code-level security vulnerabilities)
- Functional bugs that do not pose a security risk

## Acknowledgments
We will acknowledge reporters of confirmed, valid security vulnerabilities in our public vulnerability disclosures.
