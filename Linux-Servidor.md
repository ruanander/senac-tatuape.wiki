# Servidores e Linux (Resumo Simples)

🖥️ Servidores no Mundo Corporativo
Servidores são computadores que fornecem serviços para outros (clientes).

## Exemplos:
- Arquivos
- Sites
- Banco de dados
- E-mail
- Login de usuários

📌 Analogia: como um restaurante atendendo vários clientes.

---

## Tipos de Servidores
- Servidor de arquivos → guarda documentos  
- Servidor web → hospeda sites  
- Servidor de e-mail → gerencia e-mails  
- Servidor de banco de dados → armazena dados  

---

## Data Center
Local com vários servidores funcionando juntos.

Possui:
- Refrigeração  
- Energia reserva  
- Internet rápida  
- Segurança  

📌 Analogia: uma grande biblioteca digital.

---

 Linux Server
Muito usado em empresas porque é:
- Estável  
- Seguro  
- Leve  
- Flexível  

 🔧 Kernel
É o núcleo do sistema.

Funções:
- Controla hardware  
- Gerencia memória  
- Controla processos  

📌 Analogia: motor do sistema.

---

## Distribuições Linux
- **Debian** → muito estável  
- **Ubuntu Server** → fácil de usar  
- **Red Hat (RHEL)** → corporativo (pago)  

📌 Android também usa kernel Linux.

---

## Instalação Debian (Resumo)
- Escolher: *Graphical Install*  
- Configurar idioma, rede  
- Definir senha do root  
- Usar disco inteiro com LVM  
- Selecionar:
  - SSH  
  - Utilitários padrão  

---

👤 Tipos de Usuário
- `$` → usuário comum  
- `#` → root (administrador)  

`~` = diretório pessoal

---

## Comandos Básicos
- `pwd` → mostra diretório atual  
- `ls` → lista arquivos  
- `cd` → muda diretório  
- `clear` → limpa tela  
- `history` → histórico  

---

## Comandos de Sistema
- `shutdown -h now` → desliga  
- `reboot` → reinicia  
- `exit` → sair  

---

## Gerenciamento de Pacotes
- `apt update` → atualiza lista  
- `apt install nome` → instala  

---

## Diretórios Importantes
- `/etc` → configurações  
- `/home` → usuários  
- `/root` → admin  
- `/lost+found` → recuperação de arquivos  

---

## Atalhos
- `TAB` → completa comando  
- `↑` → comandos anteriores  

---

## Rede no Linux
- `ip a` → mostra IP e MAC  

---

# Linux Server (Resumo Simples)

## 🐧 O que é Linux
Linux é muito usado em servidores porque é:
- Estável  
- Seguro  
- Flexível  

Ele é baseado em um **kernel** (núcleo do sistema).

### 🔧 Kernel
Responsável por:
- Controlar hardware  
- Gerenciar memória  
- Gerenciar processos  

📌 Analogia: é o motor do sistema.

Linux é **open source** (código aberto).

---

## 📦 Distribuições Linux
Uma distribuição é um sistema completo baseado no Linux.

Inclui:
- Programas  
- Ferramentas  
- Gerenciador de pacotes  

### Principais:
- **Debian** → estável  
- **Ubuntu Server** → fácil  
- **RHEL** → corporativo (pago)  

📌 Android também usa Linux.

---

## 🏢 Linux nas Empresas
Muito usado porque:
- Leve  
- Seguro  
- Estável  

Usado em:
- Servidores web  
- Nuvem  
- Internet  

---

## ⚙️ Instalação Debian (Resumo)
1. Graphical Install  
2. Configurar idioma e rede  
3. Criar senha root  
4. Usar disco com LVM  
5. Separar /home /var /tmp  
6. Selecionar:
   - SSH  
   - Utilitários padrão  

---

## 👤 Usuários
- `$` → comum  
- `#` → root  

`~` = pasta do usuário  

---

## ⌨️ Comandos Básicos
- `pwd` → mostra pasta atual  
- `ls` → lista arquivos  
- `cd` → muda pasta  
- `clear` → limpa tela  
- `history` → histórico  
- `exit` → sair  

---

## 🔄 Sistema
- `shutdown -h now` → desligar  
- `reboot` → reiniciar  

---

## 📦 Pacotes
- `apt update` → atualizar  
- `apt install nome` → instalar  

---

## 📁 Diretórios
- `/etc` → configurações  
- `/home` → usuários  
- `/root` → admin  
- `/lost+found` → recuperação  

---

## ⌨️ Atalhos
- `TAB` → completa comando  
- `↑` → comandos anteriores  

---

## 🌐 Rede
- `ip a` → mostra IP e MAC  

---

## 🖥️ Serviços (systemctl)
- `systemctl status serviço` → status  
- `systemctl start serviço` → iniciar  
- `systemctl stop serviço` → parar  
- `systemctl restart serviço` → reiniciar  

---

## 🔐 SSH (Acesso Remoto)
Permite acessar o servidor pela rede.

### Porta padrão:
- 22  

### Exemplo:
- Usar **PuTTY** no Windows  

Comandos:
- `systemctl status ssh`  
- `apt install openssh-server`  

---

## 🧠 Comandos Extras
- `hostname` → nome do PC  
- `hostnamectl` → info completa  

---

## ✅ Conclusão
Linux é essencial para:
- Servidores  
- Redes  
- TI  

Permite controle total do sistema e acesso remoto com SSH.