# 🛡️ Home SOC Lab — Wazuh 4.8.2

> Centro de Operações de Segurança caseiro construído com ferramentas open-source profissionais para portfólio de SOC Analyst.

![Wazuh](https://img.shields.io/badge/Wazuh-4.8.2-blue?style=flat-square&logo=linux)
![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04_LTS-orange?style=flat-square&logo=ubuntu)
![VirtualBox](https://img.shields.io/badge/VirtualBox-7.x-blue?style=flat-square)
![Status](https://img.shields.io/badge/Status-Em_Progresso-yellow?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## 📋 Sobre o Projeto

Este projeto documenta a construção de um **Home SOC Lab** completo utilizando ferramentas profissionais open-source. O objetivo é demonstrar habilidades práticas em:

- Operação de SIEM (Security Information and Event Management)
- Detecção e análise de ameaças em tempo real
- Configuração de redes isoladas para laboratório
- Simulação de ataques e resposta a incidentes
- Documentação técnica profissional

---

## 🏗️ Arquitetura

```
┌─────────────────────────────────────────────────────────┐
│                    HOST WINDOWS                         │
│                                                         │
│  ┌──────────────────────┐   ┌──────────────────────┐   │
│  │  VM 1 — WAZUH SERVER │   │  VM 2 — WINDOWS 10   │   │
│  │  Ubuntu 26.04 LTS    │   │  Estação monitorada   │   │
│  │  192.168.10.10       │   │  192.168.10.20        │   │
│  │  8GB RAM / 80GB SSD  │   │  4GB RAM / 40GB       │   │
│  └──────────┬───────────┘   └──────────┬────────────┘  │
│             │                          │                │
│  ┌──────────┴───────────┐   ┌──────────┴────────────┐  │
│  │  VM 3 — KALI LINUX   │   │  VM 4 — UBUNTU SERVER │  │
│  │  Máquina de ataque   │   │  Servidor alvo        │  │
│  │  192.168.10.30       │   │  192.168.10.40        │  │
│  │  4GB RAM / 30GB      │   │  2GB RAM / 20GB       │  │
│  └──────────────────────┘   └──────────────────────-┘  │
│                                                         │
│         [Host-Only Network: 192.168.10.0/24]            │
└─────────────────────────────────────────────────────────┘
```

---

## 🛠️ Stack Tecnológico

| Ferramenta | Versão | Função |
|---|---|---|
| **Wazuh Manager** | 4.8.2 | SIEM + EDR central |
| **Wazuh Indexer** | 4.8.2 | Elasticsearch — banco de logs |
| **Wazuh Dashboard** | 4.8.2 | Kibana — visualização e alertas |
| **Filebeat** | 4.8.2 | Coleta e envio de logs |
| **Suricata** | 6.x | IDS/IPS — detecção de ataques de rede |
| **Sysmon** | Latest | Telemetria avançada Windows |
| **VirtualBox** | 7.x | Hipervisor |
| **Kali Linux** | Latest | Plataforma de ataques simulados |

---

## ✅ Progresso do Lab

### Fase 1 — Infraestrutura
- [x] VirtualBox instalado com Extension Pack
- [x] Rede Host-Only criada (192.168.10.0/24) via VBoxManage
- [x] Kali Linux configurado — IP: 192.168.10.30
- [x] Ubuntu 26.04 LTS instalado — IP: 192.168.10.10

### Fase 2 — SIEM
- [x] Wazuh 4.8.2 All-in-One instalado
- [x] Dashboard acessível via HTTPS
- [x] 96 alertas detectados automaticamente

### Fase 3 — Agentes (Em andamento)
- [ ] Agente Wazuh no Kali Linux
- [ ] Windows 10 instalado e configurado
- [ ] Sysmon com config SwiftOnSecurity
- [ ] Agente Wazuh no Windows 10

### Fase 4 — Detecção
- [ ] Suricata IDS instalado e integrado
- [ ] Regras customizadas de detecção
- [ ] Mapeamento MITRE ATT&CK

### Fase 5 — Simulação de Ataques
- [ ] Port Scan com Nmap detectado
- [ ] Brute-force SSH com Hydra detectado
- [ ] PowerShell malicioso detectado
- [ ] Relatórios de incidente documentados

### Fase 6 — Portfólio
- [ ] Dashboard com prints documentados
- [ ] Playbooks de resposta a incidentes
- [ ] Post LinkedIn publicado

---

## 🚧 Desafios Superados

Durante a instalação, vários problemas técnicos foram encontrados e resolvidos:

**1. Rede Host-Only sem opção na UI do VirtualBox**
- Solução: Criação via linha de comando com `VBoxManage`

**2. OOM Killer matando o Elasticsearch**
- Causa: VM com apenas 4GB RAM
- Solução: Aumentar para 8GB antes da instalação

**3. Incompatibilidade Wazuh 4.7 + Ubuntu 26.04**
- Solução: Migração para Wazuh 4.8.2 com parâmetro `-i`

**4. Arquivo netplan salvo com extensão errada (.ymal)**
- Solução: Cópia com nome correto via `cat`

---

## 📊 Dashboard

> *Screenshots do dashboard serão adicionados após configuração dos agentes*

---

## 🎯 Event IDs Monitorados

| Event ID | Descrição |
|---|---|
| 4624 | Login bem-sucedido |
| 4625 | Falha de login — brute-force |
| 4648 | Logon com credenciais explícitas |
| 4688 | Novo processo criado |
| 4698 | Tarefa agendada criada |
| 4720 | Conta de usuário criada |
| 4728 | Membro adicionado a grupo privilegiado |
| Sysmon 1 | Processo criado com linha de comando |
| Sysmon 3 | Conexão de rede — C2 callback |
| Sysmon 11 | Arquivo criado em disco |

---

## 📁 Estrutura do Repositório

```
home-soc-lab/
├── README.md
├── docs/
│   ├── relatorio-progresso.pdf
│   ├── relatorio-jornada-completa.pdf
│   └── topologia-rede.md
├── configs/
│   ├── netplan/
│   │   └── 01-network.yaml
│   ├── wazuh/
│   │   └── local_rules.xml
│   └── sysmon/
│       └── sysmonconfig.xml
├── scripts/
│   └── (em breve)
├── playbooks/
│   └── (em breve)
└── screenshots/
    └── (em breve)
```

---

## 🚀 Como Replicar

### Requisitos de Hardware
- RAM: mínimo 16GB (recomendado 24GB)
- Disco: SSD recomendado
- CPU: 4+ núcleos com suporte a virtualização

### Passo a Passo Rápido

```bash
# 1. Criar rede Host-Only no VirtualBox
VBoxManage hostonlyif create
VBoxManage hostonlyif ipconfig "VirtualBox Host-Only Ethernet Adapter" --ip 192.168.10.1 --netmask 255.255.255.0

# 2. Configurar IP estático no Ubuntu (netplan)
# /etc/netplan/01-network.yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: no
      addresses:
        - 192.168.10.10/24
      gateway4: 192.168.10.1

# 3. Instalar Wazuh All-in-One
curl -sO https://packages.wazuh.com/4.8/wazuh-install.sh
sudo bash wazuh-install.sh -a -i

# 4. Acessar dashboard
# https://192.168.10.10
# Usuário: admin
```

---

## 📚 Referências

- [Documentação oficial Wazuh](https://documentation.wazuh.com)
- [MITRE ATT&CK Framework](https://attack.mitre.org)
- [SwiftOnSecurity Sysmon Config](https://github.com/SwiftOnSecurity/sysmon-config)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)

---

## 👨‍💻 Sobre o Autor

**Maycon Alexandre Santana de Oliveira**  
Profissional em transição para Cibersegurança — Blue Team / SOC Analyst  
📍 João Pessoa, PB — Brasil  
🎖️ Ex-militar do Exército Brasileiro  
🎓 CST em Segurança da Informação — Unipê

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/maycon-alexandre-b6ba183a9/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=flat-square&logo=github)](https://github.com/mayconalexandre1299-bit)

---

*Este projeto faz parte de uma série de laboratórios práticos de cibersegurança documentados para portfólio profissional.*
