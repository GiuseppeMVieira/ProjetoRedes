# 🖧 Linear Routing Lab — Debian + VirtualBox

> Configuração de roteamento linear entre 3 VMs Debian e 1 VM Windows em ambiente virtualizado com Oracle VirtualBox, incluindo NAT, IP Forwarding e roteamento estático.

**Alunos:** Giuseppe Melloni Vieira · Gustavo Muhlegger  
**Disciplina:** Redes de Computadores

---

## 📋 Índice

- [Visão Geral](#-visão-geral)
- [Topologia](#-topologia)
- [Pré-requisitos](#-pré-requisitos)
- [Configuração do VirtualBox](#-configuração-do-virtualbox)
- [Configuração do Debian 01](#-passo-1-configuração-do-debian-01)
- [Configuração do Debian 02 (Roteador)](#-passo-2-configuração-do-debian-02-roteador)
- [Configuração do Debian 03](#-passo-3-configuração-do-debian-03)
- [Configuração do Windows](#-passo-4-configuração-do-windows)
- [Testes de Conectividade](#-passo-5-testes-de-conectividade)
- [Resumo](#-resumo)

---

## 📌 Visão Geral

Este lab demonstra a configuração de uma topologia de rede linear utilizando máquinas virtuais Debian no Oracle VirtualBox. O objetivo é compreender na prática os conceitos de:

- **Roteamento estático** entre sub-redes distintas
- **IP Forwarding** no kernel Linux
- **NAT/Masquerading** com `iptables` para acesso à internet
- **Switches virtuais** com Internal Network do VirtualBox

---

## 🗺 Topologia

```
                        ┌─────────────────────────────────┐
                        │          [Internet]              │
                        │               │                  │
                        │          (enp0s3 - NAT)          │
                        │          [Debian 02]             │
                        │     (enp0s8)     (enp0s9)        │
                        │        │               │         │
                        │   [switch01]       [switch02]    │
                        │        │               │         │
                        │   (enp0s3)         (enp0s3)      │
                        │   [Debian 01]      [Debian 03]   │
                        │  10.0.0.2/24      172.16.0.2/24  │
                        │                    (enp0s8)      │
                        │                        │         │
                        │                   [switch03]     │
                        │                        │         │
                        │                  (Conexão local) │
                        │                   [Windows]      │
                        │                 192.168.0.2/24   │
                        └─────────────────────────────────┘
```

---

## 🖥 Endereçamento IP

| Máquina   | Interface      | Endereço IP      | Gateway        | Função                          |
|-----------|----------------|------------------|----------------|---------------------------------|
| Debian 01 | enp0s3         | `10.0.0.2/24`    | `10.0.0.1`     | Host — sub-rede 10.x            |
| Debian 02 | enp0s3         | DHCP             | —              | Saída para internet (NAT)       |
| Debian 02 | enp0s8         | `10.0.0.1/24`    | —              | Gateway do Debian 01            |
| Debian 02 | enp0s9         | `172.16.0.1/24`  | —              | Gateway do Debian 03            |
| Debian 03 | enp0s3         | `172.16.0.2/24`  | `172.16.0.1`   | Host — sub-rede 172.x           |
| Debian 03 | enp0s8         | `192.168.0.1/24` | —              | Gateway do Windows (switch03)   |
| Windows   | Conexão local  | `192.168.0.2/24` | `192.168.0.1`  | Host — sub-rede 192.x           |

---

## ⚙️ Pré-requisitos

- [Oracle VirtualBox](https://www.virtualbox.org/) instalado
- 3 VMs com **Debian** instalado (qualquer versão estável recente)
- 1 VM com **Windows** instalado
- Acesso root ou `sudo` nas VMs Linux

---

## 🔧 Configuração do VirtualBox

Cada VM precisa ter seus adaptadores de rede configurados como **Rede Interna** (Internal Network). O nome da rede interna funciona como um **switch virtual** — VMs com o mesmo nome ficam na mesma rede.

### Debian 01

| Adaptador   | Tipo         | Nome do Switch |
|-------------|--------------|----------------|
| Adaptador 1 | Rede Interna | `switch01`     |

### Debian 02

| Adaptador   | Tipo         | Nome do Switch |
|-------------|--------------|----------------|
| Adaptador 1 | **NAT**      | —              |
| Adaptador 2 | Rede Interna | `switch01`     |
| Adaptador 3 | Rede Interna | `switch02`     |

### Debian 03

| Adaptador   | Tipo         | Nome do Switch |
|-------------|--------------|----------------|
| Adaptador 1 | Rede Interna | `switch02`     |
| Adaptador 2 | Rede Interna | `switch03`     |

### Windows

| Adaptador   | Tipo         | Nome do Switch |
|-------------|--------------|----------------|
| Adaptador 1 | Rede Interna | `switch03`     |

> **⚠️ Importante:** O nome das redes internas deve ser **exatamente igual** entre as VMs que precisam se comunicar. O VirtualBox cria o switch virtual automaticamente pelo nome.

---

## 📦 Passo 1: Configuração do Debian 01

Edite o arquivo de interfaces:

```bash
sudo vim /etc/network/interfaces
```

Configure a interface estática:

```
auto lo
iface lo inet loopback

auto enp0s3
iface enp0s3 inet static
    address 10.0.0.2
    netmask 255.255.255.0
    gateway 10.0.0.1
```

Reinicie e verifique:

```bash
sudo systemctl restart networking
ip a
```

✅ Confirme que `enp0s3` exibe `10.0.0.2/24`.

---

## 📦 Passo 2: Configuração do Debian 02 (Roteador)

### 2.1 — Interfaces de rede

```bash
sudo vim /etc/network/interfaces
```

```
auto lo
iface lo inet loopback

auto enp0s3
iface enp0s3 inet dhcp

auto enp0s8
iface enp0s8 inet static
    address 10.0.0.1
    netmask 255.255.255.0

auto enp0s9
iface enp0s9 inet static
    address 172.16.0.1
    netmask 255.255.255.0
```

```bash
sudo systemctl restart networking
ip a
```

✅ Confirme: `enp0s8 → 10.0.0.1` e `enp0s9 → 172.16.0.1`.

---

### 2.2 — Habilitar IP Forwarding

```bash
sudo vim /etc/sysctl.conf
```

Descomente a linha:

```
net.ipv4.ip_forward=1
```

Aplique:

```bash
sudo sysctl -p
# Saída esperada: net.ipv4.ip_forward = 1
```

---

### 2.3 — Configurar NAT (Masquerading)

Instale o `iptables-persistent`:

```bash
sudo apt update
sudo apt install iptables-persistent
```

> Durante a instalação, confirme para salvar as regras IPv4 e IPv6.

Adicione a regra de masquerading:

```bash
sudo iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE
```

Salve para persistir após reinicialização:

```bash
sudo netfilter-persistent save
```

> Esta regra substitui o IP de origem dos pacotes que saem pela `enp0s3` pelo IP público do Debian 02, permitindo que todas as máquinas internas acessem a internet.

---

## 📦 Passo 3: Configuração do Debian 03

O Debian 03 possui **duas interfaces**: conectada ao Debian 02 (`enp0s3`) e conectada ao Windows (`enp0s8`).

```bash
sudo vim /etc/network/interfaces
```

```
auto lo
iface lo inet loopback

auto enp0s3
iface enp0s3 inet static
    address 172.16.0.2
    netmask 255.255.255.0
    gateway 172.16.0.1
    dns-nameservers 8.8.8.8 1.1.1.1

auto enp0s8
iface enp0s8 inet static
    address 192.168.0.1
    netmask 255.255.255.0
```

```bash
sudo systemctl restart networking
ip a
```

✅ Confirme: `enp0s3 → 172.16.0.2` e `enp0s8 → 192.168.0.1`.

### Rota estática para a rede do Debian 01

```bash
sudo ip route add 10.0.0.0/24 via 172.16.0.1
```

> Instrui o Debian 03 a enviar pacotes destinados à rede `10.0.0.0/24` pelo gateway `172.16.0.1` (Debian 02).

---

## 📦 Passo 4: Configuração do Windows

### 4.1 — IP estático via Painel de Controle

1. Painel de Controle → Rede e Internet → Central de Rede e Compartilhamento
2. Alterar as configurações do adaptador
3. Botão direito em **Conexão local** → Propriedades
4. Selecione **TCP/IPv4** → Propriedades
5. Configure:

| Campo               | Valor           |
|---------------------|-----------------|
| Endereço IP         | `192.168.0.2`   |
| Máscara de sub-rede | `255.255.255.0` |
| Gateway padrão      | `192.168.0.1`   |
| DNS preferencial    | `8.8.8.8`       |
| DNS alternativo     | `1.1.1.1`       |

**Alternativa via CMD (Administrador):**

```cmd
netsh interface ip set address name="Conexão local" static 192.168.0.2 255.255.255.0 192.168.0.1
```

### 4.2 — Desativar Firewall

**Via Painel de Controle:**  
Firewall do Windows → Ativar ou desativar → Desativar para redes privadas e públicas.

**Via CMD (Administrador):**

```cmd
netsh advfirewall set allprofiles state off
```

> Para reativar: `netsh advfirewall set allprofiles state on`

---

## ✅ Passo 5: Testes de Conectividade

### No Debian 03

```bash
# Gateway (Debian 02)
ping 172.16.0.1

# Debian 01 (roteado via Debian 02)
ping 10.0.0.2

# Windows (sub-rede local)
ping 192.168.0.2

# Internet
ping 8.8.8.8

# DNS
ping google.com
```

### No Windows (CMD)

```cmd
ipconfig /all
ping 192.168.0.1
ping 172.16.0.1
ping 10.0.0.2
ping 8.8.8.8
ping google.com
```

### No Debian 02 — Monitorar tráfego

```bash
sudo apt install tcpdump
sudo tcpdump -i enp0s9 icmp
```

Execute os pings do Debian 03 enquanto o `tcpdump` estiver rodando — você verá os pacotes ICMP de `172.16.0.2` chegando ao roteador.

---

## 📊 Resumo

```
Debian 01  ──[switch01]──  Debian 02  ──[switch02]──  Debian 03  ──[switch03]──  Windows
10.0.0.2                  10.0.0.1                   172.16.0.2                 192.168.0.2
            (NAT para internet ↑)
```

### Funcionalidades habilitadas no Debian 02

| Funcionalidade      | Comando                                                   | Efeito                              |
|---------------------|-----------------------------------------------------------|-------------------------------------|
| IP Forwarding       | `net.ipv4.ip_forward=1` em `/etc/sysctl.conf`            | Roteamento entre interfaces         |
| NAT / Masquerading  | `iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE` | Acesso à internet para redes internas |
| Persistência do NAT | `netfilter-persistent save`                               | Regras sobrevivem a reinicializações |

---

## 📚 Conceitos Abordados

- `Internal Network` no VirtualBox como switch virtual isolado
- Arquivo `/etc/network/interfaces` para configuração estática
- `sysctl` para parâmetros do kernel em tempo de execução
- `iptables` e NAT/Masquerading para compartilhamento de internet
- `ip route` para roteamento estático entre sub-redes
- `tcpdump` para inspeção de pacotes em tempo real

---

<div align="center">

**Redes de Computadores · VirtualBox · Debian · Linux Networking**

</div>
