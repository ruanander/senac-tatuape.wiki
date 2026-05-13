# Servidores e Linux (Resumo Simples)

 Servidores no Mundo Corporativo
Servidores são computadores que fornecem serviços para outros (clientes).

 Exemplos:
- Arquivos
- Sites
- Banco de dados
- E-mail
- Login de usuários

 Analogia: como um restaurante atendendo vários clientes.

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

 Tipos de Usuário
- `$` → usuário comum  
- `#` → root (administrador)  

`~` = diretório pessoal

---

 Comandos Básicos
- `pwd` → mostra diretório atual  
- `ls` → lista arquivos  
- `cd` → muda diretório  
- `clear` → limpa tela  
- `history` → histórico  

---

 Comandos de Sistema
- `shutdown -h now` → desliga  
- `reboot` → reinicia  
- `exit` → sair  

---

 Gerenciamento de Pacotes
- `apt update` → atualiza lista  
- `apt install nome` → instala  

---

 Diretórios Importantes
- `/etc` → configurações  
- `/home` → usuários  
- `/root` → admin  
- `/lost+found` → recuperação de arquivos  

---

 Atalhos
- `TAB` → completa comando  
- `↑` → comandos anteriores  

---

 Rede no Linux
- `ip a` → mostra IP e MAC  

---

# Linux Server (Resumo Simples)

 O que é Linux
Linux é muito usado em servidores porque é:
- Estável  
- Seguro  
- Flexível  

Ele é baseado em um **kernel** (núcleo do sistema).

 Kernel
Responsável por:
- Controlar hardware  
- Gerenciar memória  
- Gerenciar processos  

 Analogia: é o motor do sistema.

Linux é **open source** (código aberto).

---

 Distribuições Linux
Uma distribuição é um sistema completo baseado no Linux.

Inclui:
- Programas  
- Ferramentas  
- Gerenciador de pacotes  

 Principais:
- **Debian** → estável  
- **Ubuntu Server** → fácil  
- **RHEL** → corporativo (pago)  

 Android também usa Linux.

---

 Linux nas Empresas
Muito usado porque:
- Leve  
- Seguro  
- Estável  

Usado em:
- Servidores web  
- Nuvem  
- Internet  

---

 Instalação Debian (Resumo)
1. Graphical Install  
2. Configurar idioma e rede  
3. Criar senha root  
4. Usar disco com LVM  
5. Separar /home /var /tmp  
6. Selecionar:
   - SSH  
   - Utilitários padrão  

---

 Usuários
- `$` → comum  
- `#` → root  

`~` = pasta do usuário  

---

 Comandos Básicos
- `pwd` → mostra pasta atual  
- `ls` → lista arquivos  
- `cd` → muda pasta  
- `clear` → limpa tela  
- `history` → histórico  
- `exit` → sair  

---

 Sistema
- `shutdown -h now` → desligar  
- `reboot` → reiniciar  

---

 Pacotes
- `apt update` → atualizar  
- `apt install nome` → instalar  

---

 Diretórios
- `/etc` → configurações  
- `/home` → usuários  
- `/root` → admin  
- `/lost+found` → recuperação  

---

 Atalhos
- `TAB` → completa comando  
- `↑` → comandos anteriores  

---

 Rede
- ip a → mostra IP e MAC  

---

 Serviços (systemctl)
- `systemctl status serviço` → status  
- `systemctl start serviço` → iniciar  
- `systemctl stop serviço` → parar  
- `systemctl restart serviço` → reiniciar  

---

 SSH (Acesso Remoto)
Permite acessar o servidor pela rede.

 Porta padrão:
- 22  

 Exemplo:
- Usar **PuTTY** no Windows  

Comandos:
- `systemctl status ssh`  
- `apt install openssh-server`  

---

 Comandos Extras
- `hostname` → nome do PC  
- `hostnamectl` → info completa  

---

 Conclusão
Linux é essencial para:
- Servidores  
- Redes  
- TI  

Permite controle total do sistema e acesso remoto com SSH.

---

## Instalação Debian — Servidor Web (Resumo Simples)

 Instalação do Debian
Durante a instalação:

- Nome de domínio: `domain.com.br`  
- Ler mídia adicional: **Não**  
- Proxy: deixar em branco  
- Perguntas: seguir com **Sim**  

 Seleção de Software
Selecionar apenas:
- Servidor Web  
- Servidor SSH  
- Utilitários padrão  

---

 IP Fixo
Exemplo:
- IP: 10.26.44.222 
- Gateway: 10.26.44.1  

 Passos:
bash
cd /etc/network
cp interfaces interfaces.bkp
nano interfaces


Alterar:

iface enp0s3 inet static
    address 10.26.44.222
    netmask 255.255.255.0
    gateway 10.26.44.1


Comentar:

#auto enp0s3


Salvar:

- Ctrl + O
- Enter
- Ctrl + X


 DNS

apt install systemd-resolved
systemctl status systemd-resolved


Configurar:

cd /etc/systemd
cp resolved.conf resolved.conf.bkp
nano resolved.conf


Adicionar:

[Resolve]
DNS=8.8.8.8 8.8.4.4


Reiniciar:

systemctl restart systemd-resolved


 Reiniciar Rede

systemctl restart networking
 ou
reboot

---

 Testes

Ver IP:

ip a

Testar DNS:

ping google.com

Testar rede (Windows):

ping 10.26.44.222

---

 Servidor Web (Apache)

Parar:

systemctl stop apache2

Iniciar:

systemctl start apache2

Acessar no navegador:

http://10.26.44.222

---

 Criar Página Web

cd /var/www/html
rm index.html
nano index.html

Exemplo:

```

<!DOCTYPE html>
<html>
<head>
<title>Hello World</title>
</head>
<body>
<h1>Hello World</h1>
<p>SEUNOME</p>
</body>
</html>

```

Salvar:

Ctrl + O
Enter
Ctrl + X

---

 Resultado

Acessando:

http://10.26.44.222

→ sua página aparece

---

 Resumo

Foi configurado:

Debian
IP fixo
DNS
Apache
Página HTML

---

 Conclusão

Você criou um servidor web completo:

Montou o servidor
Definiu IP fixo
Configurou internet (DNS)
Criou um site

 Simples assim: servidor pronto e funcionando!

---

# WordPress + LAMP

## O que é WordPress
- Criar sites, blogs e lojas
- Muito usado na internet

## O que é LAMP
- Linux = sistema
- Apache = servidor
- MariaDB/MySQL = banco
- PHP = linguagem

## Preparação
bash
systemctl status apache2

---

Banco de Dados

- apt install mariadb-server
- systemctl status mariadb
- mariadb-secure-installation

---

Criar Banco

mariadb


Modificações


CREATE DATABASE wordpress;
CREATE USER 'admin'@'localhost' IDENTIFIED BY '123@senac';
GRANT ALL PRIVILEGES ON wordpress.* TO 'admin'@'localhost';
FLUSH PRIVILEGES;
quit

---

PHP + phpMyAdmin

- apt install php phpmyadmin
- systemctl restart apache2
- php -v


Acessar:
http://ip/phpmyadmin

Ajustar memóriaAcessar:
http://ip/phpmyadmin

---

Ajustar memória

- cd /etc/php/8.x/apache2/
- cp php.ini php.ini.bkp
- nano php.ini

Alterar:
memory_limit = 512M

- systemctl restart apache2

---

Instalar WordPress

- cd /var/www/html
- rm index.html

- cd ..
- wget https://wordpress.org/latest.tar.gz
- tar -xzvf latest.tar.gz

- rsync -avP wordpress/ /var/www/html/
- chown -R www-data:www-data /var/www/html

---

Finalizar

Acessar:
http://IP_DO_SERVIDOR

---

Conclusão

- Linux
- Apache
- MariaDB
- PHP
- WordPress

---

# Apache Tomcat

 O que é o Tomcat?
O Apache Tomcat é um servidor que executa aplicações Java na web.

Usado para:
- Sistemas web em Java
- APIs
- Aplicações corporativas

Analogia:
Apache entrega HTML  
Tomcat executa Java e gera páginas dinâmicas  

---

 Etapas Gerais
- Instalar Debian  
- Configurar rede  
- Instalar Java  
- Instalar Tomcat  
- Configurar acesso  

---

 Instalar Debian
- Graphic Install  
- Domínio: opcional  
- Senha do root  

Particionamento:
- Assistido com LVM  
- /home, /var e /tmp separados  

Selecionar:
- Servidor SSH  
- Utilitários padrão  

Login:
root  

---

 Configurar Rede

Testes:
bash
ping google.com
ip a

Teste em outro PC:

ping IP_DO_SERVIDOR

---

Instalar Java

apt install default-jdk

Verificar:

java -version
javac -version

---

Instalar Tomcat

apt install tomcat11 tomcat11-admin tomcat11-examples tomcat11-docs

Verificar:

systemctl status tomcat11

Acessar:
http://IP_DO_SERVIDOR:8080

---

Criar Usuário Admin

cd /etc/tomcat11
cp tomcat-users.xml tomcat-users.xml.bkp
nano tomcat-users.xml

Adicionar:

<user username="admin" password="SUA_SENHA" roles="manager-gui,admin-gui"/>

Reiniciar:

systemctl restart tomcat11

---

Acessar Painel

http://IP_DO_SERVIDOR:8080

Login:

Usuário: admin
Senha: definida
Informações Importantes
Porta padrão: 8080
Apache usa porta 80
Segurança
Acesso admin pode ser restrito
Recomenda-se limitar por IP

## Conclusão

Você configurou:

Debian
Rede
Java
Tomcat

Resumo:

Debian = base
Java = funcionamento
Tomcat = servidor Java

Servidor pronto para aplicações web em Java

---

# 🌐 SERVIDORES + LINUX + WINDOWS + WEB + BANCO + TOMCAT

---

# 🐧 LINUX SERVER (DEBIAN)

## 📌 Conceito
Linux é um sistema operacional:
- Estável
- Seguro
- Flexível
- Muito usado em servidores

### Kernel
Responsável por:
- Hardware
- Memória
- Processos

---

## 📂 Comandos básicos
```bash
pwd
ls
cd /
cd ..
cd ~
clear
history
ip a
cat arquivo.txt
```

## ⚙️ Sistema
```bash
shutdown -h now
reboot
```

## 📦 Pacotes
```bash
apt update
apt install nome
```

---

## 📁 Diretórios importantes
- /etc → configurações
- /home → usuários
- /root → admin
- /lost+found → recuperação

---

# 🌍 SERVIDOR WEB (APACHE)

## 📌 Controle
```bash
systemctl start apache2
systemctl stop apache2
systemctl status apache2
```

## 📄 Criar site
```bash
cd /var/www/html
rm index.html
nano index.html
```

### HTML básico
```html
<h1>Hello World</h1>
```

---

# 🌐 REDE (IP FIXO)

```bash
cd /etc/network
cp interfaces interfaces.bkp
nano interfaces
```

Configurar:
```
iface enp0s3 inet static
 address 10.0.0.10
 netmask 255.255.255.0
 gateway 10.0.0.1
```

Reiniciar:
```bash
reboot
```

---

# 🐘 WORDPRESS + LAMP

## 📌 LAMP
- Linux
- Apache
- MariaDB
- PHP

---

## 🗄️ Banco de Dados
```bash
apt install mariadb-server
systemctl status mariadb
mariadb-secure-installation
```

Criar banco:
```sql
CREATE DATABASE wordpress;
CREATE USER 'admin'@'localhost' IDENTIFIED BY '123@senac';
GRANT ALL PRIVILEGES ON wordpress.* TO 'admin'@'localhost';
FLUSH PRIVILEGES;
```

---

## 🧠 PHP + phpMyAdmin
```bash
apt install php phpmyadmin
systemctl restart apache2
php -v
```

Acessar:
```
http://IP/phpmyadmin
```

---

## ⚡ Ajustar memória
```bash
cd /etc/php/8.x/apache2/
cp php.ini php.ini.bkp
nano php.ini
```

Alterar:
```
memory_limit = 512M
```

```bash
systemctl restart apache2
```

---

## 📥 Instalar WordPress
```bash
cd /var/www/html
rm index.html
cd ..
wget https://wordpress.org/latest.tar.gz
tar -xzvf latest.tar.gz
rsync -avP wordpress/ /var/www/html/
chown -R www-data:www-data /var/www/html
```

Acessar:
```
http://IP_DO_SERVIDOR
```

---

# ☕ APACHE TOMCAT

## 📌 Instalar Java
```bash
apt install default-jdk
java -version
```

## 📌 Instalar Tomcat
```bash
apt install tomcat11 tomcat11-admin
systemctl status tomcat11
```

Acessar:
```
http://IP:8080
```

---

## 👤 Usuário admin
```bash
cd /etc/tomcat11
nano tomcat-users.xml
```

Adicionar:
```xml
<user username="admin" password="123" roles="manager-gui,admin-gui"/>
```

```bash
systemctl restart tomcat11
```

---

# 🗄️ MYSQL + WORKBENCH

## Criar usuário
```bash
mysql -u root -p
```

```sql
CREATE USER 'dba'@'%' IDENTIFIED BY '123@senac';
GRANT ALL PRIVILEGES ON *.* TO 'dba'@'%';
FLUSH PRIVILEGES;
```

---

## 💻 Workbench
- Criar conexão (IP + usuário dba)
- Executar com Ctrl + Enter

---

## 💾 Backup
Exportar:
- Administration → Data Export

Importar:
- Data Import/Restore

---

# 🪟 WINDOWS SERVER

## 📌 Funções
- Active Directory
- DHCP
- DNS
- Arquivos
- Segurança

---

## 🔧 Configurar IP
```
IP: 192.168.1.10
Máscara: 255.255.255.0
Gateway: 192.168.1.1
```

---

## 🧠 Active Directory

### Criar OU
- Novo → Unidade Organizacional

### Criar usuário
- Novo → Usuário

### Adicionar ao domínio
- Sistema → Alterar → Domínio

---

# 🧩 DHCP

Configurar escopo:
- IP inicial/final
- Gateway
- DNS

---

# 💾 RAID

## RAID 1
- Espelho
- Alta segurança

## RAID 5
- Melhor desempenho
- 3 discos

---

# 🧠 RESUMO FINAL

Linux → sistema  
Apache → site  
MariaDB → banco  
PHP → lógica  
WordPress → site pronto  
Tomcat → Java web  
Windows Server → rede corporativa  

---

# 🚀 RESULTADO FINAL

Você montou:
- Servidor Linux
- Servidor Web
- Banco de Dados
- WordPress
- Tomcat
- Active Directory
- DHCP
- RAID

👉 Isso é base profissional de TI

---

# ☕ TOMCAT + MYSQL + WORKBENCH + BACKUP

---

# 🗄️ Criar Usuário Administrador no MySQL

## Acessar MySQL
```bash
mysql -u root -p
```

Digite a senha do root.

---

## Criar usuário DBA
```sql
CREATE USER 'dba'@'%' IDENTIFIED BY '123@senac';
```

### 📌 Explicação
- `%` = permite acesso de qualquer IP

---

## Dar permissões
```sql
GRANT ALL PRIVILEGES ON *.* TO 'dba'@'%';
FLUSH PRIVILEGES;
```

### 🧠 Analogia
O usuário `dba` funciona como um administrador geral do banco de dados.

---

# 💻 MYSQL WORKBENCH

## 📌 O que é?
Ferramenta gráfica para gerenciar bancos de dados MySQL.

### 🧠 Analogia
É como um “VS Code” do banco de dados.

---

# 🔌 Criar Conexão

## Passo a passo
1. Abrir MySQL Workbench
2. Clicar em `+` (Nova conexão)

Preencher:
- Nome da conexão → ServidorDB
- Host → IP do servidor
- Usuário → dba

3. Clique em OK

---

# 🔑 Conectar

1. Clique na conexão criada
2. Digite a senha
3. Conecte

---

# ▶️ Executar Comandos

## Atalho
```text
Ctrl + Enter
```

---

## Exemplos
```sql
SHOW DATABASES;

USE agenda;

SELECT * FROM contatos;
```

---

# 💾 BACKUP DO BANCO

## Exportar Backup

### Caminho
```text
Administration → Data Export
```

### Passos
1. Selecionar banco
2. Escolher:
```text
Dump Structure and Data
```
3. Clique em:
```text
Start Export
```

---

## 🧠 Analogia
Backup é como tirar uma foto do banco de dados para recuperação futura.

---

# ❌ APAGAR BANCO

```sql
DROP DATABASE agenda;
```

⚠️ Remove tudo permanentemente.

---

# ♻️ RESTAURAR BACKUP

## Importante
Antes de restaurar:
```sql
CREATE DATABASE agenda;
```

---

## Importar Backup

### Caminho
```text
Administration → Data Import/Restore
```

### Passos
1. Selecione o backup
2. Escolha o banco
3. Clique em:
```text
Start Import
```

---

# 🔒 SEGURANÇA

## Mais seguro
Ao invés de:
```sql
'dba'@'%'
```

Use:
```sql
'dba'@'192.168.0.%'
```

Isso limita acesso apenas à rede local.

---

# 🌐 Uso Real

Muito usado em:
- Sistemas Web
- Tomcat + MySQL
- APIs
- Aplicações empresariais

---

# ✅ CONCLUSÃO

Agora você consegue:
- Criar usuários MySQL
- Acessar remotamente
- Usar MySQL Workbench
- Fazer backup
- Restaurar banco

---

# 🚀 RESUMO FINAL

```text
Usuário DBA → administrador do banco
Workbench → interface gráfica
Backup → segurança
Restore → recuperação
Tomcat + MySQL → ambiente profissional
```