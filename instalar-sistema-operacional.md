## Observações Importantes
1. Sempre criar MÍDIA de instalação

Para instalar sistemas operacionais NÃO baixe o arquivo ISO e coloque dentro do pendrive manualmente.
Use sempre a ferramenta “Criar mídia”, pois ela faz:

✔ Formatação correta do pendrive
✔ Criação do setor de boot
✔ Copia os arquivos prontos para instalação

## Linux Mint – Instalação pelo Pendrive
Site oficial

https://linuxmint.com/download.php

Passo a passo

Conecte o pendrive com o Linux Mint já criado (via balenaEtcher, Rufus ou MintStick).

Reinicie o computador e escolha Boot pelo pendrive.

Na tela inicial, escolha Start Linux Mint (modo live).

Dentro do sistema, clique em Install Linux Mint.

Na etapa do disco:

Escolha "Apagar disco e instalar Linux Mint"

Isso remove o sistema anterior do HD/SSD.

Finalize a instalação, reinicie e remova o pendrive.

O Linux Mint já iniciará normalmente.

## Windows 11 – Instalação pelo Pendrive
Site oficial

https://www.microsoft.com/pt-br/software-download/windows11

---

# 🖥️ Instalação do Windows 11

## Como instalar o Windows 11 com ou sem requisitos

---

## **1. Início da Instalação**

1. Insira o **pendrive bootável do Windows 11** no computador.
2. Reinicie o PC e selecione o pendrive como dispositivo de boot.
3. A instalação abrirá automaticamente → clique em **Avançar**, **Instalar agora**.
4. Escolha a **versão do Windows 11** desejada.
5. Aceite os **termos de licença**.

---

## **⚠️ Caso o PC NÃO tenha os requisitos oficiais do Windows 11**

Você poderá burlar as exigências de:

* TPM 2.0
* Secure Boot
* Processador suportado
* Quantidade mínima de RAM
* Armazenamento mínimo

Para isso, siga os passos abaixo.

---

# 🚨 Instalar Windows 11 SEM requisitos

## **PASSO A PASSO COMPLETO**

### **1. Abra o CMD**

Durante a tela de seleção de versões do Windows:

Pressione:

```
Shift + F10
```

Isso abrirá o **Prompt de Comando (CMD)**.

---

### **2. Abra o Editor de Registro (Regedit)**

No CMD digite:

```
regedit
```

Pressione **Enter**.

---

### **3. Navegue até a chave correta**

No Regedit, abra o caminho:

```
HKEY_LOCAL_MACHINE → SYSTEM → Setup
```

---

### **4. Criar a chave *LabConfig***

Clique com o **botão direito** em **Setup**
→ **Novo → Chave**
→ Nomeie como:

```
LabConfig
```

---

### **5. Criar os valores que fazem o Bypass**

Dentro da chave **LabConfig**, no lado direito, clique em área vazia →
**Novo → Valor DWORD (32 bits)**

Crie os seguintes itens, exatamente assim:

```
ByPassTPMCheck
ByPassSecureBootCheck
ByPassRAMCheck
ByPassStorageCheck
ByPassCPUCheck
```

---

### **6. Ativar cada bypass**

Para **cada** valor criado:

1. Clique com o botão direito
2. Escolha **Modificar**
3. No campo *Dados do valor*, coloque:

```
1
```

---

## **7. Fechar tudo e continuar a instalação**

* Feche o **Regedit**
* Feche o **CMD**
* Volte para a instalação do Windows e prossiga normalmente.

---

## **8. Escolher o disco e instalar**

1. Selecione o seu HD/SSD
2. Exclua as partições antigas se quiser instalação limpa
3. Clique em **Avançar**

O Windows 11 será instalado normalmente, mesmo em PCs sem requisitos oficiais.

---

# ✔️ Pronto!

O Windows 11 inicializará sem erros e funcionará mesmo sem Secure Boot, TPM ou CPU compatível.