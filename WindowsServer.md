# Windows Server + RAID + Tipos de Rede

## Windows Server

### O que é
- Sistema da Microsoft para empresas
- Gerencia rede, usuários e serviços

**Resumo:** “cérebro da empresa”

---

### Funções

#### Usuários (Active Directory)
- Criar contas
- Definir permissões
- Controlar login

#### Arquivos
- Compartilhar pastas
- Controlar acesso

#### Serviços
- DHCP → IP automático
- DNS → nomes para IP
- Web → sites
- Impressão

#### Segurança
- Senhas
- Firewall
- Controle de acesso

#### Virtualização
- Hyper-V (máquinas virtuais)

---

### Diferença

| Windows comum | Windows Server |
|-------------|--------------|
| Uso pessoal | Uso empresarial |
| 1 usuário | Vários usuários |
| Simples | Avançado |

---

### Versões
- **Standard** → básico
- **Datacenter** → completo

---

### Instalação
- Iniciar ISO
- Escolher idioma
- Selecionar: Datacenter (GUI)

---

### NIC Teaming
- Junta placas de rede
- Mais velocidade
- Redundância

---

### IP Fixo (exemplo)
- IP: 192.168.31.10
- Máscara: 255.255.255.0
- Gateway: 192.168.31.1

---

## RAID

### O que é
- Uso de vários discos
- Mais segurança e desempenho

⚠️ RAID NÃO substitui backup

---

### RAID 1 (Espelho)
- 2 discos
- Um copia o outro

✔ Segurança alta  
❌ Usa mais espaço  

---

### RAID 5 (Paridade)
- 3+ discos
- Dados distribuídos

✔ Melhor uso de espaço  
✔ Bom desempenho  
❌ Mais complexo  

---

### Comparação

| Tipo | Discos | Segurança | Desempenho | Espaço |
|------|--------|----------|------------|--------|
| RAID 1 | 2 | Alta | Normal | 50% |
| RAID 5 | 3+ | Média/Alta | Bom | Melhor |

---

## Tipos de Rede

### Workgroup
- Sem servidor
- Cada PC separado
- Pouca segurança

**Resumo:** rede simples

---

### Cliente-Servidor (Active Directory)
- Servidor controla tudo
- Login centralizado
- Mais seguro

**Resumo:** rede profissional

---

### Active Directory (AD)
- Controla usuários
- Centraliza acesso
- Servidor vira:
  - Domain Controller (DC)

---

### Estrutura
Exemplo:
- ruan.tec
- sp.ruan.tec
- sc.ruan.tec

---

### RODC
- Servidor somente leitura
- Usado em filiais

---

## DHCP

### O que é
- Distribui IP automaticamente

---

### Exemplo de escopo
- IP: 192.168.31.100 → 192.168.31.200
- Gateway: 192.168.31.1
- DNS: 192.168.31.10

---

### Teste
ipconfig

---

## Resumo Final

- Windows Server → gerencia tudo
- RAID → protege dados
- AD → controla usuários
- DHCP → entrega IP
- DNS → resolve nomes

💡 Isso forma uma rede completa e profissional

---

# Active Directory — OU e Usuários

## O que é uma OU (Unidade Organizacional)

A OU (Organizational Unit) é usada para:

- Organizar usuários
- Separar setores (RH, TI, Financeiro)
- Aplicar regras específicas

**Analogia:**  
É como uma gaveta de escritório → organiza e separa documentos.

---

## Criar Unidade Organizacional (OU)

### Passo a passo

1. Abrir:
   - Ferramentas → Usuários e Computadores do Active Directory

2. Clique com botão direito no domínio (ex: bruss.tec)

3. Vá em:
   - Novo → Unidade Organizacional

4. Defina um nome:
   - Ex: TI, Financeiro

5. Clique em OK

---

## Criar Usuários

### Passo a passo

1. Entre na OU criada

2. Clique com botão direito → Novo → Usuário

3. Preencha:
   - Nome
   - Sobrenome
   - Nome de logon

4. Defina a senha

### Opções de senha

- Usuário deve alterar senha no próximo logon
- Usuário não pode alterar senha
- Senha nunca expira
- Conta desativada

5. Clique em:
   - Avançar → Concluir

---

## Gerenciar Usuários

### Ativar ou desativar

- Botão direito no usuário:
  - Habilitar conta
  - Desabilitar conta

### Exemplos

- Bruss → não pode alterar senha  
- Ander → senha nunca expira + conta desativada  
- Daniel → deve alterar senha no próximo login  

---

## Criar Administrador Reserva

### Objetivo

Evitar perda de acesso ao servidor.

### Passos

1. Vá em:
   - Users

2. Clique com botão direito em:
   - Administrador → Copiar

3. Crie novo usuário

4. Marque:
   - Senha nunca expira

5. Mova para a OU desejada

---

## Adicionar Computador ao Domínio

### Testar DNS

No cliente:

```
ping ruan.tec
```

---

### Entrar no domínio

1. Vá em:
   - Configurações → Sistema → Sobre

2. Clique em:
   - Configurações avançadas do sistema

3. Aba:
   - Nome do computador → Alterar

4. Selecione:
   - Domínio

5. Digite:
   - ruan.tec

---

### Autenticação

- Digite usuário e senha do administrador

Se aparecer mensagem de boas-vindas → funcionou

---

### Reiniciar

- Reinicie o computador

---

### Testar login

- Clique em:
  - Outro usuário

- Faça login com usuário criado no servidor

---

## Verificar no Servidor

- Active Directory → Computers  
- O computador aparecerá listado

---

## Controlar Acesso dos Usuários

### Restrições

1. Abrir usuário
2. Aba: Conta

---

### Horário de login

- Definir dias e horários permitidos

---

### Restringir computadores

1. Clique em:
   - Fazer logon em

2. Selecione:
   - Os seguintes computadores

3. Adicione os PCs

---

## Analogia

É como um cartão de acesso:

- Só funciona em certos lugares
- Só funciona em certos horários

---

## Conclusão

Você aprendeu:

- Criar OUs → organização
- Criar usuários → controle
- Adicionar máquinas ao domínio → centralização
- Aplicar regras → segurança

---

## Resumo Final

- OU → organização  
- Usuários → controle  
- Domínio → centralização  
- Regras → segurança  

➡️ Base de redes corporativas modernas

---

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
\\ruan.tec\home$\%USERNAME%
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
http://192.168.31.10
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
C:\inetpub\wikizelda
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
IP: 192.168.31.10
```

---

## Testar DNS

```cmd
ping www.site.tec
```

---

## Exemplos de hostnames

```text
www.sitezin.tec
www.wikizelda.tec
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
ruan.tec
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