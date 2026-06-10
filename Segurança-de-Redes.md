# Active Directory, GPO, Compartilhamento e IIS

## Active Directory (AD)

### Criar Unidade Organizacional (UO)
Caminho:

```text
Usuários e Computadores do Active Directory
→ Novo
→ Unidade Organizacional
```

Função:
Organizar usuários e setores.

---

### Criar Usuário
Caminho:

```text
Novo → Usuário
```

Função:
Criar contas para os usuários do domínio.

---

### Criar Grupo
Caminho:

```text
Novo → Grupo
```

Configurações recomendadas:

```text
Tipo: Segurança
Escopo: Global
```

Função:
Gerenciar permissões usando grupos.

---

### Adicionar usuários ao grupo
Caminho:

```text
Grupo → Membros → Adicionar
```

Função:
Inserir usuários no grupo.

---

# Compartilhamento de Pastas

## Compartilhar pasta simples

```text
Propriedades
→ Compartilhamento
```

Função:
Compartilhar pasta na rede.

---

## Compartilhamento avançado

```text
Propriedades
→ Compartilhamento Avançado
```

Função:
Controle detalhado de acesso.

---

## Permissões NTFS

```text
Propriedades
→ Segurança
→ Avançadas
```

Função:
Controlar o que o usuário pode fazer na pasta.

---

## Acessar compartilhamento

```text
\\SERVIDOR
```

Exemplo:

```text
\\SRV-ARQUIVOS
```

---

# Scripts de Logon

## Pasta padrão dos scripts

```text
C:\Windows\SYSVOL\sysvol\DOMINIO\scripts
```

---

## Mapear unidade de rede

```bat
net use P: \\SERVIDOR\PASTA
```

Exemplo:

```bat
net use P: \\SRV-ARQUIVOS\Projetos
```

---

## Manter unidade após reiniciar

```bat
net use P: \\SERVIDOR\PASTA /persistent:yes
```

---

## Remover unidade de rede

```bat
net use P: /delete
```

---

## Abrir programa automaticamente

```bat
start "C:\Programa.exe"
```

Exemplo:

```bat
start "C:\Program Files\Google\Chrome\Application\chrome.exe"
```

---

## Abrir site automaticamente

```bat
start https://www.google.com
```

---

## Exemplo completo de script

```bat
net use P: \\SRV-ARQUIVOS\Projetos

start "C:\Program Files\Google\Chrome\Application\chrome.exe"

start https://www.google.com
```

Salvar como:

```text
logon.cmd
```

---

# Pasta Base (Home Folder)

## Compartilhamento oculto

```text
home$
```

O símbolo `$` deixa o compartilhamento oculto.

---

## Caminho da pasta base

```text
\\DOMINIO\home$\%USERNAME%
```

Exemplo:

```text
\\bruss.tec\home$\%USERNAME%
```

---

## Unidade da pasta base

```text
H:
```

---

## Enumeração baseada em acesso

Caminho:

```text
Gerenciador do Servidor
→ Compartilhamentos
→ Propriedades
→ Configurações
```

Ativar:

```text
Habilitar enumeração baseada em acesso
```

Função:
Usuário vê apenas as pastas que possui acesso.

---

# GPO (Group Policy)

## Atualizar políticas

```cmd
gpupdate /force
```

---

## Ocultar Disco C:

Caminho:

```text
Configuração do Usuário
→ Políticas
→ Modelos Administrativos
→ Explorador de Arquivos
```

Política:

```text
Ocultar estas unidades específicas em Meu Computador
```

---

## Bloquear acesso ao Disco C:

Política:

```text
Impedir o acesso a unidades do Meu Computador
```

---

## Bloquear CMD

Caminho:

```text
Configuração do Usuário
→ Modelos Administrativos
→ Sistema
```

Política:

```text
Impedir o acesso ao Prompt de Comando
```

---

## Bloquear PowerShell

Política:

```text
Não executar aplicativos especificados do Windows
```

Executáveis:

```text
powershell.exe
powershell_ise.exe
pwsh.exe
```

---

# IIS (Servidor Web)

## Instalar IIS

Caminho:

```text
Gerenciar
→ Adicionar Funções e Recursos
→ Servidor Web (IIS)
```

---

## Pasta padrão do site

```text
C:\inetpub\wwwroot
```

---

## Testar IIS

No navegador:

```text
http://IP_DO_SERVIDOR
```

Exemplo:

```text
http://192.168.32.10
```

---

## Criar novo site

Caminho:

```text
Sites
→ Adicionar Site
```

---

## Pasta do segundo site

```text
C:\inetpub\Tabuadinha
```

---

# DNS

## Criar Zona DNS

Caminho:

```text
DNS
→ Nova Zona
```

---

## Criar Registro A

```text
Novo Host (A)
```

Exemplo:

```text
Nome: www
IP: 192.168.32.10
```

---

## Testar DNS

```cmd
ping www.site.tec
```

---

## Exemplos de hostnames

```text
www.janelinha.tec
www.tabuadinha.tec
```

---

# Informações Importantes

## IP do servidor

```text
192.168.32.10
```

---

## Domínio exemplo

```text
bruss.tec
```

---

## Compartilhamento exemplo

```text
\\SRV-ARQUIVOS\Projetos
```

---

# Resultado Final

Você configurou:

- Active Directory
- Compartilhamento de arquivos
- Scripts de logon
- Pasta base
- GPO
- IIS
- DNS
- Ambiente corporativo completo