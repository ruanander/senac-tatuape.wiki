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