# 🔐 Brute Force Security Lab: Kali Linux & Medusa (DIO Challenge)

> [🇧🇷 Português](#-português) | [🇺🇸 English](#-english)

---

## 🇧🇷 Português

### 📌 Visão Geral
Projeto prático desenvolvido como desafio da **DIO (Digital Innovation One)** com o objetivo de simular cenários reais de ataque de força bruta e *password spraying* em um ambiente controlado e isolado, além de documentar estratégias defensivas (**Blue Team**) para mitigação das vulnerabilidades encontradas.

> **⚠️ Aviso Legal:** Todos os testes foram executados exclusivamente em laboratório local isolado (rede *Host-Only* no VirtualBox) contra alvos intencionalmente vulneráveis. Nunca utilize estas técnicas contra sistemas sem autorização explícita.

### 🛠️ Arquitetura do Ambiente
* **Hypervisor:** Oracle VM VirtualBox
* **Rede:** Host-Only Adapter (`vboxnet0` — isolada da internet)
* **Atacante:** Kali Linux
* **Alvo:** Metasploitable 2 (`192.168.56.101`)
* **Ferramentas:** Nmap, Medusa v2.3, Enum4linux, DVWA (*Damn Vulnerable Web Application*)

### 📁 Estrutura do Repositório
```text
dio-bruteforce-medusa-lab/
├── README.md
├── wordlists/
│   ├── users.txt
│   └── passwords.txt
└── images/
    ├── 01-nmap-recon.png
    ├── 02-ftp-bruteforce.png
    ├── 03-dvwa-webform.png
    └── 04-smb-spraying.png
