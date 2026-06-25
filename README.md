# 🌐 Networking Labs

Laboratório prático de redes de computadores — topologias, protocolos, VLANs e firewall.

[![Status](https://img.shields.io/badge/Status-Em_Desenvolvimento-yellow?style=flat)]()
[![Cisco](https://img.shields.io/badge/Cisco_Packet_Tracer-1BA0D7?style=flat&logo=cisco&logoColor=white)]()

---

## 🎯 Objetivo

Praticar e documentar conceitos fundamentais de redes de computadores, desde subnetting e roteamento até VLANs, firewall e protocolos de rede, usando simuladores e laboratórios virtuais.

---

## 🛠️ Tecnologias usadas

- Cisco Packet Tracer
- GNS3
- VirtualBox (roteadores virtuais)
- Wireshark (análise de tráfego)
- pfSense / iptables (firewall)
- Protocolos: TCP/IP, OSPF, RIP, BGP (básico)

---

## 🧱 Arquitetura

```
[ Internet ]
     |
  [ Firewall / Roteador ]
     |
  [ Switch Core ]
     ├── VLAN 10 — Servidores
     ├── VLAN 20 — Usuários
     └── VLAN 30 — Gerência
```

> Topologias detalhadas: `/images/`

---

## ⚙️ Passo a passo

### Lab 1 — Subnetting básico

```
Rede: 192.168.1.0/24
Subdivisão em 4 sub-redes:
  - 192.168.1.0/26   → Servidores
  - 192.168.1.64/26  → Usuários
  - 192.168.1.128/26 → Wireless
  - 192.168.1.192/26 → Gerência
```

### Lab 2 — Configuração de VLAN (Cisco)

```bash
# Criar VLAN
Switch(config)# vlan 10
Switch(config-vlan)# name Servidores

# Atribuir porta à VLAN
Switch(config)# interface fa0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
```

### Lab 3 — Roteamento estático

```bash
# Adicionar rota estática no Linux
sudo ip route add 10.0.0.0/24 via 192.168.1.1
```

> Documentação completa em `/labs/` e `/docs/`

---

## 🖼️ Prints

<!-- Adicionar capturas de tela das topologias aqui -->
> Imagens disponíveis em `/images/`

---

## 📚 O que aprendi

- Modelo OSI e TCP/IP na prática
- Subnetting e cálculo de sub-redes
- Configuração de VLANs e trunking
- Roteamento estático e dinâmico (OSPF)
- Configuração de firewall com iptables e pfSense
- Análise de pacotes com Wireshark
- DNS, DHCP e resolução de nomes
