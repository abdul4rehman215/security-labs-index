# 🧪 Labs index

745 hands-on labs across 24 repositories, grouped by skill, so you don't have to open them one at a time.

These are course labs: guided practice I worked through while studying. They are not certifications, and the Red Hat titles are course names. For my own projects, go to [SOC-SOAR-ECOSYSTEM-AWS](https://github.com/abdul4rehman215/SOC-SOAR-ECOSYSTEM-AWS).

| If you are looking for | Go to |
|---|---|
| SIEM, detection and incident response | [SOC, SIEM and incident response](#-soc-siem-and-incident-response) |
| Scanning, hardening and governance | [Vulnerability, product and governance](#-vulnerability-product-and-governance) |
| Linux skills | [Linux and Red Hat administration](#-linux-and-red-hat-administration) |
| Containers and Ansible | [Containers, automation and integration](#-containers-automation-and-integration) |
| Scripting and analysis | [Python and data](#-python-and-data) |

## 📊 SOC, SIEM and incident response

| Repository | Labs | Covers | Start with |
|---|---:|---|---|
| [SIEM engineering](https://github.com/abdul4rehman215/Security-Information-Event-Management-SIEM) | 40 | ELK, log parsing, correlation, alerting, dashboards | [Basic correlation rules](https://github.com/abdul4rehman215/Security-Information-Event-Management-SIEM/tree/main/lab15-basic-correlation-rules), [Threat intelligence feeds](https://github.com/abdul4rehman215/Security-Information-Event-Management-SIEM/tree/main/lab23-threat-intelligence-feeds) |
| [Cyber defence](https://github.com/abdul4rehman215/Cyber-Defense-Specialist) | 20 | Wazuh, Zeek, SOAR, MITRE ATT&CK mapping | [ATT&CK mapping for detection](https://github.com/abdul4rehman215/Cyber-Defense-Specialist/tree/main/lab07-mitre-attack-mapping-for-incident-detection), [Triage with Python](https://github.com/abdul4rehman215/Cyber-Defense-Specialist/tree/main/lab11-incident-triage-with-python-automation) |
| [Incident response and adversary emulation](https://github.com/abdul4rehman215/Incident-Response-and-Adversary-Emulation) | 20 | Suricata, Volatility, forensics, response playbooks | [Memory forensics with Volatility](https://github.com/abdul4rehman215/Incident-Response-and-Adversary-Emulation/tree/main/lab03-memory-forensics-with-volatility), [Lateral movement simulation](https://github.com/abdul4rehman215/Incident-Response-and-Adversary-Emulation/tree/main/lab17-lateral-movement-simulation) |
| [Defensive security engineering](https://github.com/abdul4rehman215/Digital-Defense-Core) | 20 | Certificates, VPN, firewalls, containers, logging | [Firewall and IDS/IPS](https://github.com/abdul4rehman215/Digital-Defense-Core/tree/main/lab09-firewall-and-idsips-configuration), [Incident response simulation](https://github.com/abdul4rehman215/Digital-Defense-Core/tree/main/lab17-incident-response-simulation) |
| [Security foundations](https://github.com/abdul4rehman215/Cyber-Security-Foundations) | 20 | Linux, networking, hardening, forensics, automation | [File integrity monitoring](https://github.com/abdul4rehman215/Cyber-Security-Foundations/tree/main/lab13-file-integrity-monitoring), [Windows forensics automation](https://github.com/abdul4rehman215/Cyber-Security-Foundations/tree/main/lab17-windows-forensics-automation) |

## 🧪 Vulnerability, product and governance

| Repository | Labs | Covers | Start with |
|---|---:|---|---|
| [Vulnerability assessment](https://github.com/abdul4rehman215/Vulnerability-Assessment-in-line-with-Various-Frameworks) | 60 | OpenVAS, TLS, configuration audits, CVSS | [Checking SSL/TLS findings by hand](https://github.com/abdul4rehman215/Vulnerability-Assessment-in-line-with-Various-Frameworks/tree/main/lab13-manual-verification-of-ssl-tls-findings), [Docker image scanning](https://github.com/abdul4rehman215/Vulnerability-Assessment-in-line-with-Various-Frameworks/tree/main/lab25-automated-docker-image-scanning) |
| [CIS controls](https://github.com/abdul4rehman215/CIS-Top-20-Controls) | 30 | Hardening, encryption, backups, patching | [Secure endpoint configuration](https://github.com/abdul4rehman215/CIS-Top-20-Controls/tree/main/lab05-secure-configuration-for-endpoints), [Hardening a Linux system](https://github.com/abdul4rehman215/CIS-Top-20-Controls/tree/main/lab23-hardening-linux-system) |
| [Product security](https://github.com/abdul4rehman215/Product-Security-Supply-Chain-Assurance) | 20 | Reverse engineering, protocol analysis, fuzzing | [Decompiling with Ghidra](https://github.com/abdul4rehman215/Product-Security-Supply-Chain-Assurance/tree/main/lab11-decompile-binaries-ghidra-dotpeek), [Fuzzing with Boofuzz](https://github.com/abdul4rehman215/Product-Security-Supply-Chain-Assurance/tree/main/lab17-fuzz-network-protocols-boofuzz) |
| [Human risk and security culture](https://github.com/abdul4rehman215/Human-Risk-and-Security-Culture-Leadership-Program) | 20 | Awareness, training design, culture metrics | [Human risk assessment](https://github.com/abdul4rehman215/Human-Risk-and-Security-Culture-Leadership-Program/tree/main/lab01-introduction-to-human-risk-assessment), [Measuring security culture](https://github.com/abdul4rehman215/Human-Risk-and-Security-Culture-Leadership-Program/tree/main/lab15-metrics-for-measuring-security-culture) |

## 🐧 Linux and Red Hat administration

| Repository | Labs | Covers | Start with |
|---|---:|---|---|
| [Linux basics](https://github.com/abdul4rehman215/Linux-Industrial-Security-Basics) | 60 | Files, permissions, users, logs, networking | [File permissions](https://github.com/abdul4rehman215/Linux-Industrial-Security-Basics/tree/main/lab05-file-permissions), [Firewall with UFW](https://github.com/abdul4rehman215/Linux-Industrial-Security-Basics/tree/main/lab39-basic-firewall-ufw) |
| [Linux security administration](https://github.com/abdul4rehman215/Linux-Security-Administration-Specialist) | 20 | SSH, firewalls, auditd, Fail2Ban, SELinux | [Auditing with auditd](https://github.com/abdul4rehman215/Linux-Security-Administration-Specialist/tree/main/lab15-security-auditing-with-auditd), [Configuring SELinux](https://github.com/abdul4rehman215/Linux-Security-Administration-Specialist/tree/main/lab19-configuring-selinux-for-security) |
| [RHEL administration](https://github.com/abdul4rehman215/Red-Hat-System-Administration) | 40 | Storage, networking, logging, services | [Analysing and storing logs](https://github.com/abdul4rehman215/Red-Hat-System-Administration/tree/main/lab11-analyzing-and-storing-logs), [Systemd timers](https://github.com/abdul4rehman215/Red-Hat-System-Administration/tree/main/lab29-systemd-timers-for-task-scheduling) |
| [RHCSA-aligned practice](https://github.com/abdul4rehman215/Red-Hat-Certified-System-Administrator-RHCSA) | 40 | Shell, storage, SELinux, automation | [Logical volumes](https://github.com/abdul4rehman215/Red-Hat-Certified-System-Administrator-RHCSA/tree/main/lab29-managing-logical-volumes), [SELinux management](https://github.com/abdul4rehman215/Red-Hat-Certified-System-Administrator-RHCSA/tree/main/lab33-selinux-management) |
| [RHCSA-aligned practice, rapid track](https://github.com/abdul4rehman215/Red-Hat-Certified-System-Administrator-Rapid-Track) | 40 | Administration, recovery, tuning, containers | [Securing SSH](https://github.com/abdul4rehman215/Red-Hat-Certified-System-Administrator-Rapid-Track/tree/main/lab27-configuring-and-securing-ssh), [Controlling the boot process](https://github.com/abdul4rehman215/Red-Hat-Certified-System-Administrator-Rapid-Track/tree/main/lab31-controlling-the-boot-process) |
| [RHEL security](https://github.com/abdul4rehman215/Red-Hat-Certified-Specialist-in-Security-Linux) | 20 | OpenSCAP, FreeIPA, SELinux, encryption | [SSH hardening](https://github.com/abdul4rehman215/Red-Hat-Certified-Specialist-in-Security-Linux/tree/main/lab09-ssh-hardening), [Disk encryption with LUKS](https://github.com/abdul4rehman215/Red-Hat-Certified-Specialist-in-Security-Linux/tree/main/lab13-configuring-luks-disk-encryption) |
| [RHEL performance tuning](https://github.com/abdul4rehman215/Red-Hat-Certified-Specialist-in-Performance-Tuning) | 20 | CPU, memory, disk, kernel tracing | [Performance analysis with sar](https://github.com/abdul4rehman215/Red-Hat-Certified-Specialist-in-Performance-Tuning/tree/main/lab07-performance-analysis-with-sar), [Tracing with eBPF](https://github.com/abdul4rehman215/Red-Hat-Certified-Specialist-in-Performance-Tuning/tree/main/lab19-using-ebpf-for-system-performance-analysis) |
| [Performance tuning across physical, virtual and cloud](https://github.com/abdul4rehman215/Red-Hat-Performance-Tuning-Linux-in-Physical-Virtual-and-Cloud) | 20 | Bottleneck analysis, tuned, virtualization | [Analysis with strace](https://github.com/abdul4rehman215/Red-Hat-Performance-Tuning-Linux-in-Physical-Virtual-and-Cloud/tree/main/lab07-analyzing-system-performance-using-strace), [Tuning for containers](https://github.com/abdul4rehman215/Red-Hat-Performance-Tuning-Linux-in-Physical-Virtual-and-Cloud/tree/main/lab19-performance-tuning-for-containers) |

## 🐳 Containers, automation and integration

| Repository | Labs | Covers | Start with |
|---|---:|---|---|
| [Containers](https://github.com/abdul4rehman215/Red-Hat-Certified-Specialist-in-Containers) | 40 | Podman, image building, Compose, Kubernetes | [Layer caching](https://github.com/abdul4rehman215/Red-Hat-Certified-Specialist-in-Containers/tree/main/lab07-layer-caching-and-optimization), [Securing images with least privilege](https://github.com/abdul4rehman215/Red-Hat-Certified-Specialist-in-Containers/tree/main/lab25-securing-images-with-least-privilege) |
| [Ansible automation](https://github.com/abdul4rehman215/Red-Hat-Enterprise-Linux-Automation-with-Ansible) | 20 | Playbooks, roles, Vault, orchestration | [Using roles](https://github.com/abdul4rehman215/Red-Hat-Enterprise-Linux-Automation-with-Ansible/tree/main/lab09-using-roles-in-playbooks), [Error handling and debugging](https://github.com/abdul4rehman215/Red-Hat-Enterprise-Linux-Automation-with-Ansible/tree/main/lab19-error-handling-and-debugging) |
| [Linux services with Ansible](https://github.com/abdul4rehman215/Red-Hat-Certified-Specialist-in-Services-Management-Automation) | 20 | DNS, DHCP, file sharing, mail, monitoring | [DNS with BIND](https://github.com/abdul4rehman215/Red-Hat-Certified-Specialist-in-Services-Management-Automation/tree/main/lab07-configuring-dns-with-bind), [Central logging with rsyslog](https://github.com/abdul4rehman215/Red-Hat-Certified-Specialist-in-Services-Management-Automation/tree/main/lab15-centralized-logging-with-rsyslog) |
| [Cloud-native integration](https://github.com/abdul4rehman215/Red-Hat-Certified-Specialist-in-Cloud-native-Integration) | 20 | Apache Camel, Kafka, REST, OpenShift | [Messaging with Kafka](https://github.com/abdul4rehman215/Red-Hat-Certified-Specialist-in-Cloud-native-Integration/tree/main/lab09-asynchronous-messaging-with-kafka), [Camel routes on OpenShift](https://github.com/abdul4rehman215/Red-Hat-Certified-Specialist-in-Cloud-native-Integration/tree/main/lab13-deploying-camel-routes-on-openshift) |

## 🐍 Python and data

| Repository | Labs | Covers | Start with |
|---|---:|---|---|
| [Python for security automation](https://github.com/abdul4rehman215/Python-Programming-AI-Augmented-Security-Automation-and-Cloud-Simulation) | 39 | FastAPI, PostgreSQL, testing, Grafana, CI | [Exploit, fix, test](https://github.com/abdul4rehman215/Python-Programming-AI-Augmented-Security-Automation-and-Cloud-Simulation/tree/main/lab27-exploit-fix-test), [Healthcare logs without the patient data](https://github.com/abdul4rehman215/Python-Programming-AI-Augmented-Security-Automation-and-Cloud-Simulation/tree/main/lab33-healthcare-pack-safe-logging-and-sanitization) |
| [Python core to advanced](https://github.com/abdul4rehman215/Python-Deep-Dive) | 39 | Files, regex, testing, threads, command-line tools | [SQLite](https://github.com/abdul4rehman215/Python-Deep-Dive/tree/main/lab29-basic-sqlite-usage), [Command-line data processor](https://github.com/abdul4rehman215/Python-Deep-Dive/tree/main/lab39-cli-data-processor) |
| [Data science](https://github.com/abdul4rehman215/Data-Science-With-Python) | 57 | pandas, statistics, ML, NLP, forecasting | [Anomalies in transaction logs](https://github.com/abdul4rehman215/Data-Science-With-Python/tree/main/04-statistics-and-probability-for-data-science/lab32-detecting-anomalies-in-transaction-logs), [Sentiment analysis](https://github.com/abdul4rehman215/Data-Science-With-Python/tree/main/06-applied-nlp-natural-language-processing/lab43-sentiment-analysis-on-edtech-feedback) |

## 🤖 AI courses

These follow a course module by module, so they are not counted in the lab total.

| Repository | What it follows |
|---|---|
| [AI Advanced course](https://github.com/abdul4rehman215/AI-Advanced-Course-Portfolio) | Twelve modules from AI basics to retrieval apps, including an [Urdu voice chatbot](https://github.com/abdul4rehman215/AI-Advanced-Course-Portfolio/tree/main/12-rag-and-langchain-pipeline/assignments/assignment-09-urdu-voice-chatbot) |
| [Hugging Face courses](https://github.com/abdul4rehman215/Hugging-Face-AI-Learning-Portfolio) | Agents, LLM and MCP courses |
| [Kaggle AI Agents intensive](https://github.com/abdul4rehman215/Kaggle-AI-Agents-Vibe-Coding-Portfolio) | Five days on agents, tools, skills and agent security |

## 👨‍💻 Who did these

Abdul Rehman, SOC analyst in Jubail, Saudi Arabia. My [GitHub profile](https://github.com/abdul4rehman215) shows the project work, and I'm on [LinkedIn](https://linkedin.com/in/abdul4rehman215).
