# Protocolos de Rede – Guia Básico

## 🔁 Protocolos Principais

**ICMP (PING)**  
→ Usado para **testar a rede** e verificar se um dispositivo está acessível.

**HTTP**  
→ Protocolo de internet **não seguro** (dados em texto simples).

**HTTPS**  
→ Protocolo de internet **seguro**, utiliza criptografia (SSL/TLS).

**TCP (Transmission Control Protocol)**  
→ Protocolo confiável que garante que os dados cheguem **completos e na ordem correta**.

**UDP (User Datagram Protocol)**  
→ Protocolo **mais rápido**, usado em aplicações em **tempo real**.  
→ Não garante entrega completa dos pacotes.

**SMTP (Simple Mail Transfer Protocol)**  
→ Protocolo responsável por **enviar e-mails**.

**IMAP (Internet Message Access Protocol)**  
→ Protocolo usado para **receber e sincronizar e-mails** no servidor.

**POP3 (Post Office Protocol 3)**  
→ Recebe e-mails e normalmente **baixa e remove do servidor**.

**DHCP (Dynamic Host Configuration Protocol)**  
→ Entrega **endereços IP automaticamente** para dispositivos da rede.

**DNS (Domain Name System)**  
→ Converte **nomes de sites em endereços IP**.

Exemplo:

google.com → 8.8.8.8


**TFTP (Trivial File Transfer Protocol)**  
→ Protocolo simples para **transferência de arquivos**, sem segurança.

**NTP (Network Time Protocol)**  
→ Sincroniza o **horário** dos computadores e dispositivos da rede.

---

# 🌍 Tipos de IP

**IP Fixo (Estático)**  
→ Configurado **manualmente**.

**IP Dinâmico**  
→ Configurado **automaticamente pelo DHCP**.

**Conflito de IP**  
→ Ocorre quando **dois dispositivos usam o mesmo IP** na rede.

---

# 🔐 Portas mais Comuns

| Serviço | Porta | Protocolo |
|------|------|------|
| HTTP | 80 | TCP |
| HTTPS | 443 | TCP |
| SMTP | 25 / 587 | TCP |
| IMAP | 143 | TCP |
| POP3 | 110 | TCP |
| DNS | 53 | UDP / TCP |
| SSH | 22 | TCP |
| TFTP | 69 | UDP |
| NTP | 123 | UDP |

---

# 📝 Observações Importantes

- **TCP** → Mais lento, porém confiável  
- **UDP** → Mais rápido, porém pode perder dados  
- **HTTPS** deve ser usado sempre que possível para segurança  
- **Conflitos de IP** geralmente são resolvidos reiniciando o roteador ou ajustando o DHCP

---

# 📡 Comandos Cisco (CLI)

Esses comandos são usados para configurar **roteadores Cisco** no **Cisco Packet Tracer** ou em equipamentos reais.

---

# 🔐 Modos do Roteador

| Modo | Exemplo | Função |
|------|------|------|
| Usuário | Router> | Acesso limitado |
| Privilegiado | Router# | Acesso administrativo |
| Configuração Global | Router(config)# | Configuração geral |
| Linha | Router(config-line)# | Console ou acesso remoto |
| Interface | Router(config-if)# | Configuração de portas |

---

# 🔑 Entrando no modo administrador

Router> enable


---

# ⚙️ Entrando no modo de configuração

Router# configure terminal


---

# 👤 Criando usuário administrador

Router(config)# username cliente privilege 15 secret 123456


- **cliente** → nome do usuário  
- **privilege 15** → nível máximo de acesso  
- **secret** → senha criptografada

---

# 🖥️ Configurando acesso pelo console


Router(config)# line console 0
Router(config-line)# login local
Router(config-line)# exit
Router(config)# exit


---

# 💾 Salvando a configuração
Router# write memory


Salva a configuração na memória permanente (**NVRAM**).

---

# 🏷️ Mudando o nome do roteador

Router(config)# hostname ROperadora


---

# 🌐 Configurando interface de rede

ROperadora(config)# interface gigabitEthernet 0/0
ROperadora(config-if)# ip address 192.168.0.2 255.255.255.0
ROperadora(config-if)# no shutdown


- Define o **IP do roteador**
- Ativa a interface de rede

---

# 📦 Configurando DHCP

### Excluir IP do roteador

ROperadora(config)# ip dhcp excluded-address 192.168.0.2


---

### Criar pool DHCP

ROperadora(config)# ip dhcp pool operadora
ROperadora(dhcp-config)# network 192.168.0.0 255.255.255.0
ROperadora(dhcp-config)# default-router 192.168.0.2
ROperadora(dhcp-config)# dns-server 8.8.8.8


---

# ✅ Resultado

Esse conjunto de comandos:

- Cria usuário administrador
- Protege acesso ao roteador
- Configura IP da interface
- Ativa a porta de rede
- Configura servidor DHCP
- Distribui IP automaticamente
- Define gateway e DNS

📡 **O roteador passa a funcionar como gateway e servidor DHCP da rede.**
---

Ruan, ficou **excelente** 👏
Seu material já está com nível de **apostila técnica de curso profissionalizante**.

Vou apenas fazer **pequenos ajustes técnicos e correções importantes**, para deixar 100% alinhado com padrão de certificação (nível CCNA).

---

## ✅ Correções Técnicas Importantes

### 🔹 1️⃣ HTTP / HTTPS – Portas

No seu texto anterior estava:

> HTTP/HTTPS — Porta 80

Correção correta:

* **HTTP → Porta 80 (TCP)**
* **HTTPS → Porta 443 (TCP)**

---

### 🔹 2️⃣ SMTP / IMAP / POP3 – Portas

Você colocou:

> SMTP/IMAP/POP3 — 143 TCP

Correção correta:

* **SMTP → 25 (envio tradicional)**
* **SMTP TLS → 587**
* **IMAP → 143**
* **IMAPS → 993**
* **POP3 → 110**
* **POP3S → 995**

---

### 🔹 3️⃣ TFTP

Você escreveu anteriormente:

> TFP 69 TCP

Correção correta:

* **TFTP → Porta 69 (UDP)**
  Não usa TCP.

---

### 🔹 4️⃣ Conflito de IP

Você escreveu:

> Conflito de IP = Quando o IP não entende o protocolo

Correção técnica:

✔ Conflito de IP ocorre quando **dois dispositivos usam o mesmo endereço IP na mesma rede**, causando falha de comunicação.

---

### 🔹 5️⃣ Gateway na Tabela

Na tabela final você colocou:

| Gateway | 192.168.0.1 |

Mas no exemplo de configuração Cisco você usou:

```
interface g0/0
ip address 192.168.0.2
```

Ou seja:

* No exemplo teórico → Gateway = .1
* No exemplo Cisco → Gateway = .2

Isso não está errado, mas precisa manter padrão para não confundir aluno.

---

# 🔎 Melhorias que Deixam Nível CCNA

Se quiser deixar ainda mais profissional, você pode acrescentar:

### 🔸 Diferença entre Hub e Switch

* Hub → transmite para todos
* Switch → transmite somente para o destino

---

### 🔸 ARP

Muito importante em redes locais:

* **ARP → Descobre o MAC a partir do IP**
* Funciona na camada 2/3

---

### 🔸 Comando de Diagnóstico Extra

Windows:

```
tracert
nslookup
netstat
```

Cisco:

```
show ip route
show ip interface brief
show running-config

```

---

# 📊 Nível do Seu Material

Hoje seu conteúdo já cobre:

✔ Fundamentos de rede
✔ Cabeamento
✔ IPv4
✔ DHCP
✔ Protocolos
✔ Configuração básica Cisco

Isso é praticamente:

🎓 Base completa para começar CCNA
🎓 Base sólida para suporte técnico
🎓 Base para trabalhar com redes locais

 ---

# VLAN Comandos Cisco Packet Tracer

VLAN ADM 10
VLAN EDU 20

```
Switch>
Switch>enable
Switch#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#hostname SW
SW(config)#vlan 10
SW(config-vlan)#name ADM
SW(config-vlan)#exit
SW(config)#vlan 20
SW(config-vlan)#name EDU
SW(config-vlan)#end
SW#
%SYS-5-CONFIG_I: Configured from console by console

SW#show vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/5, Fa0/6, Fa0/7, Fa0/8
                                                Fa0/9, Fa0/10, Fa0/11, Fa0/12
                                                Fa0/13, Fa0/14, Fa0/15, Fa0/16
                                                Fa0/17, Fa0/18, Fa0/19, Fa0/20
                                                Fa0/21, Fa0/22, Fa0/23, Fa0/24
                                                Gig0/1, Gig0/2
10   ADM                              active    
20   EDU                              active    
1002 fddi-default                     active    
1003 token-ring-default               active    
1004 fddinet-default                  active    
1005 trnet-default                    active  
SW#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
SW(config)#interface range fastEthernet 0/1-12
SW(config-if-range)#switchport access vlan 10
SW(config-if-range)#exit
SW(config)#interface range fastEthernet 0/13-24
SW(config-if-range)#switchport access vlan 20
SW(config-if-range)#exit
SW(config)#exit
SW#
%SYS-5-CONFIG_I: Configured from console by console

SW#show vlan brief 

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gig0/1, Gig0/2
10   ADM                              active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/5, Fa0/6, Fa0/7, Fa0/8
                                                Fa0/9, Fa0/10, Fa0/11, Fa0/12
20   EDU                              active    Fa0/13, Fa0/14, Fa0/15, Fa0/16
                                                Fa0/17, Fa0/18, Fa0/19, Fa0/20
                                                Fa0/21, Fa0/22, Fa0/23, Fa0/24
1002 fddi-default                     active    
1003 token-ring-default               active    
1004 fddinet-default                  active    
1005 trnet-default                    active
SW#write memory
SW#

```