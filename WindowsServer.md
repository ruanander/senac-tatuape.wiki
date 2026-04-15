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