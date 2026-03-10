# Monitor
🖥️ Monitor

O monitor é responsável por exibir a imagem gerada pela placa de vídeo.  
Suas características influenciam diretamente na **qualidade visual** e na **experiência nos jogos e aplicações**.

---

📊 Principais Especificações

- **Hz (Hertz):** quantidade de quadros por segundo que o monitor consegue exibir.  
  - Quanto **maior**, mais fluidez (ex.: 60Hz, 120Hz, 144Hz, 240Hz).  

- **ms (milissegundos):** tempo de resposta dos pixels.  
  - Quanto **menor**, mais rápido a tela responde, reduzindo borrões.  

- **Obs:** em monitores muito grandes, se a resolução não acompanhar, a imagem pode ficar **embaçada**.  

---

🖼️ Tipos de Painel

- **VA (Vertical Alignment):** melhor contraste e pretos mais profundos.  
- **IPS (In-Plane Switching):** cores mais vivas e ângulos de visão maiores.  
- **TN (Twisted Nematic):** menor tempo de resposta, ideal para jogos competitivos.  
- **OLED:** cada pixel emite sua própria luz, oferecendo cores intensas e pretos perfeitos.  
  - ⚠️ Risco de **burn-in** (marcas permanentes na tela se a mesma imagem ficar parada por muito tempo).  

---

🎯 Dica Final
A escolha do monitor deve estar alinhada com a **placa de vídeo** e o **uso desejado**:  
- **Competitivo** → TN ou IPS com **alta taxa de atualização**.  
- **Qualidade de imagem** → IPS, VA ou OLED.  

# Placa De Vídeo
🎮 Placa de Vídeo

As placas de vídeo utilizam o padrão **PCI Express (PCIe)**, que possui diferentes versões:  
**1.0, 2.0, 3.0, 4.0 e 5.0**.  
O encaixe usado geralmente é o **PCIe x16** (slot principal da placa-mãe).  

Além disso, existem variações de **4x, 8x e 16x**, que indicam quantas linhas de comunicação serão usadas (quanto maior, mais banda disponível).  

---

🔧 Exemplo Prático
- Se você tem uma placa de vídeo **PCIe 3.0** e instalar em uma placa-mãe com **PCIe 2.0**, haverá **perda de desempenho**.  
- Se instalar em uma placa-mãe **PCIe 4.0**, ela funcionará normalmente, mas **não aproveitará todo o potencial do slot** (ficará limitada ao 3.0).  

---

 💡 Tecnologias da Placa de Vídeo

- **Ray Tracing** → tecnologia que simula o comportamento real da luz, deixando os gráficos mais realistas.  
  ⚠️ Porém, exige muito da placa e pode causar **queda de desempenho**.  

---

📺 Observação Importante
- Uma placa de vídeo potente perde qualidade se for usada com um **monitor de baixa qualidade** (baixa taxa de atualização ou resolução). 

---

 ⚙️ Tecnologias de Vídeo e Otimização

- **DLSS (NVIDIA), FSR (AMD), XESS (Intel):**  
  Técnicas de upscaling que aumentam a taxa de quadros (FPS) renderizando o jogo em resolução menor e ampliando por IA.  

- **Frame Generation:**  
  Cria **quadros extras com IA**, aumentando o FPS aparente.  
  - 🚨 Porém, **aumenta a latência** (resposta dos comandos).  
  - Recomendado usar apenas se o **FPS base já for ≥ 60**.  

- **Tearing:**  
  “Rasgo” na imagem causado pela falta de sincronização entre a placa de vídeo e o monitor.  
  - Soluções: ativar **V-Sync**, **FreeSync** (AMD) ou **G-Sync** (NVIDIA).  

 🏷️ Classificação das Placas de Vídeo (NVIDIA)

- **XX50 → Básico / Entrada**  
  Para jogos leves, eSports e uso geral.  

- **XX60 → Intermediária-Básica**  
  Bom custo-benefício, roda a maioria dos jogos em qualidade média/alta.  

- **XX70 → Intermediária Verdadeira**  
  Excelente desempenho em jogos AAA em alta qualidade.  

- **XX80 → Topo de linha / Forte**  
  Placas de alto desempenho, ideais para 2K, 4K e Ray Tracing pesado.  

 Placa de Vídeo NVIDIA

N - Super - TI

 Placa de Vídeo AMD

N - XT - XTX


# Placa Mãe
 🖥️ Placas-Mãe para AMD  

 Soquete AM5 (Ryzen 7000, 8000, 9000)  

- **A** → Entrada (ex: A620)  
- **B** → Intermediária (ex: B650, B840, B850)  
- **X** → Topo de linha (ex: X670, X870)  

 🔝 Principais Marcas  
- ++++ **ASUS**, **Gigabyte AORUS**, **MSI**, **ASRock** (alta qualidade)  
- +++ **Biostar**, **Colorful** (mais simples)  

⚠️ **Observação:** A placa-mãe **não muda o desempenho direto** do processador, apenas oferece **mais ou menos recursos**.  

---

 🔌 Conectores da Placa-Mãe  

- **PWM** → Ventoinhas (fans)  
- **AIO_PUMP** → Bomba do water cooler  
- **Hub / Splitter** → Conectores para **ARGB** e **RGB**  
- **Controladora ARGB** → Gerencia iluminação ARGB  

 Diagnóstico  
- **Debug LED** → Indica erros (quando o PC não dá vídeo)  
- **Speaker** → Similar ao Debug, mas com **sons de alerta**  
- **CLRTC** → Reseta a BIOS  
- **POST** → Auto-teste de inicialização  

 USB  
- **USB 3.0** → Mais rápido (geralmente azul)  
- **USB-C** → Novo padrão reversível  
- **USB 2.0** → Padrão antigo  

 Outros Conectores  
- **Painel Frontal (JFP)** → Botão de ligar, reset, LEDs etc  
- **Chipset** → Gerencia toda a placa-mãe (coração do sistema)  
- **PCI Express 16X** → Placa de vídeo  
- **PCI Express 1X** → Placa de rede, som, etc  
- **PCI Express 4X** → Placa de captura, SSDs e expansões  
- **JAUD** → Áudio frontal do gabinete  
- **Bateria** → Modelo padrão **CR2032**  

# Processador

 ⚙️ Processadores

 🔢 Frequência (GHz)  
- **GHz** = frequência do processador (velocidade de operação).  
- Quanto maior, mais instruções por segundo ele pode executar.  

 🧩 Núcleos e Threads  
- **Cores (núcleos físicos):** cada núcleo executa tarefas de forma independente.  
- **Threads (núcleos lógicos):** dividem cada núcleo em processos lógicos, melhorando o desempenho em multitarefas.  
- Em geral: **mais núcleos e threads = melhor desempenho**.  

 Exemplo:  
- `2 núcleos / 2 threads` < `2 núcleos / 4 threads`  

 🖥️ Linhas de Processadores  

 AMD Ryzen  
- **Soquete AM4:** Ryzen série **1000 a 5000**  
- **Soquete AM5:** Ryzen série **7000 a 9000**  

 Intel  
- **LGA 1200:** 10ª e 11ª geração  
- **LGA 1700:** 12ª, 13ª e 14ª geração  
- **LGA 1851:** Ultra série **200**  

 🗂️ Caches  
- O **cache** funciona como memória ultrarrápida dentro do processador.  
- Ele reduz a **latência** e melhora o desempenho.  
- Para calcular o total de cache: **L2 + L3**.
- **Cache L1:** dentro de cada núcleo (mais rápido, mas menor).  
- **Cache L2:** exclusivo para cada núcleo (maior que L1).  
- **Cache L3:** compartilhado entre todos os núcleos (maior, porém mais lento).  

> Total de cache = **L2 + L3**  

 ⚡ TDP  
- **TDP (Thermal Design Power):** quantidade de **energia (Watts)** que o processador consome e que o sistema deve dissipar.  
- Exemplo: **TDP 120W** → exige resfriamento adequado.  

 🔬 Transistores  
- Quanto **menor o transistor**, menor a geração de calor.  
- Processadores com transistores menores são **mais rápidos, mais eficientes e com maior desempenho**.  


# Memória RAM

A **memória RAM** serve para carregar os dados e programas em uso no PC.  
Ela é fundamental para o desempenho do sistema, já que funciona muito mais rápido que o HD ou SSD.  

---

 📌 Memória Virtual
- Quando a RAM fica cheia, o sistema transfere parte dos dados para o **HD/SSD** (swap).  
- Isso libera espaço, mas causa **lentidão**, pois o disco é muito mais lento que a RAM.  

---

 🎮 RAM e Gráficos Integrados
- Em PCs com **gráficos integrados**, parte da memória RAM é reservada para a GPU.  
- Isso reduz a quantidade de RAM disponível para o sistema.  

---

 🧩 Rank (Organização dos Chips)
- **Rank 1 (Single Rank):** chips em apenas um lado do módulo (mais rápido).  
- **Rank 2 (Dual Rank):** chips dos dois lados (pode ser um pouco mais lento).  

---

 ⚡ Dual Channel
- Faz **duas memórias trabalharem em paralelo**, dobrando a largura de banda.  
- Regras:  
  - Em **placas com 4 slots**, deve-se colocar os pentes em canais diferentes (normalmente alternados, ex.: slots 1 e 3).  
  - Em **placas com 2 slots**, basta instalar nos dois.  

📌 **Observações:**
- Se um pente tiver **frequência maior**, ele vai se ajustar para igualar à menor.  
- É possível usar **apenas 1 pente** (Single Channel), mas perde-se desempenho.  
- Ideal comprar os pentes juntos, do mesmo modelo e frequência.  

---

 🛠️ Compatibilidade
- **AM4 = DDR4**  
- **AM5 = DDR5**  

---

 ⏱️ Latência (CL)
- **CL (CAS Latency):** tempo de resposta da memória.  
- Quanto **menor o CL**, mais rápida é a RAM.  

---

 📊 Resumindo
| Recurso | O que faz | Observação |
|---------|-----------|-------------|
| Memória Virtual | Usa HD/SSD como RAM extra | Causa lentidão |
| Dual Channel | Dobrar largura de banda | Exige pares corretos |
| Rank 1 | Chips em 1 lado | Melhor desempenho |
| Rank 2 | Chips em 2 lados | Pouco mais lento |
| CL | Latência da RAM | Menor = melhor |

# Armazenamento

O armazenamento é responsável por **guardar os dados**, como o sistema operacional, programas, jogos e arquivos pessoais.

---

 ⚙️ Principais Características

- **RPM (Rotações por Minuto):**  
  Indica a **velocidade de leitura e gravação** do disco.  
  Quanto maior o número de RPM, **mais rápido o acesso aos dados**.

- **TB / GB (Capacidade):**  
  Medem o **tamanho total de armazenamento**.  
  - **1 TB = 1024 GB**

---

 🔋 Tipos de Armazenamento

 🧠 **SSD (Solid State Drive)**
- Utiliza **chips de memória flash**, sem partes móveis.  
- Muito mais **rápido e silencioso** que o HD.  
- Ideal para:
  - Jogos  
  - Programas de trabalho  
  - Sistema operacional  
- **Vantagens:** inicialização e carregamento extremamente rápidos.  

---

 💿 **HDD (Hard Disk Drive)**
- É **mecânico**, com partes móveis internas (discos e agulha de leitura).  
- Tem **maior capacidade** por um preço mais baixo.  
- Ideal para:
  - **Backup de dados**  
  - Armazenar **grandes quantidades de arquivos**  
- **Desvantagens:** mais lento e barulhento.  

---

 📊 Comparativo Rápido

| Tipo | Velocidade | Durabilidade | Preço | Ideal Para |
|------|-------------|---------------|--------|-------------|
| **SSD** | ⚡ Muito alta | Alta | 💰 Mais caro | Jogos, SO e desempenho |
| **HDD** | 🐢 Baixa | Média | 💸 Mais barato | Backup e arquivos grandes |

---

📌 **Dica:** o ideal é **combinar** um SSD (para o sistema e programas) com um HDD (para armazenamento de dados). 

---

🔍 Especificações Importantes

- **MTBF (Mean Time Between Failures)** → tempo médio entre falhas (mede a confiabilidade).  
- **TBW (Terabytes Written)** → quantidade total de dados que podem ser gravados durante a vida útil do SSD.  

⚠️ **Aviso:**  
- **Nunca desfragmente um SSD!** Isso consome ciclos de gravação e pode **reduzir a vida útil** do dispositivo.  
- Para verificar a **saúde do SSD**, use o programa gratuito **CrystalDiskInfo**.
- **NAND:**  
  É o tipo de **memória flash** usada em **SSDs, cartões de memória e celulares**.  
  Armazena dados de forma **não volátil** (ou seja, **não apaga ao desligar o dispositivo**).  

# Fonte de Alimentação

A **fonte de alimentação** é o componente responsável por **converter a energia da tomada (AC)** em **energia contínua (DC)**, usada pelos componentes do computador — como a placa-mãe, CPU, GPU e armazenamento.  

Uma fonte de qualidade é essencial para **garantir estabilidade, segurança e durabilidade** do PC.

---

 ⚠️ Observações Importantes

- **Fontes com chave manual 110V / 220V** são **antigas e pouco seguras**.  
  🔸 **Evite esse tipo de fonte.** Prefira fontes **Full Range** (automáticas), que se ajustam sozinhas à voltagem.

---

 🏅 Certificações de Eficiência

Fontes de boa qualidade possuem **selos de eficiência energética**, que indicam o quanto da energia recebida é realmente aproveitada (sem desperdício em calor).

 **Certificação 80 Plus**

| Nível | Eficiência Mínima | Observação |
|-------|--------------------|-------------|
| **White** | 80% | Básica |
| **Bronze** | 82%–85% | Boa eficiência e custo-benefício |
| **Silver** | 85%–88% | Razoável, mas pouco comum |
| **Gold** | 87%–90% | Excelente equilíbrio entre custo e desempenho |
| **Platinum** | 90%–92% | Alta eficiência |
| **Titanium** | 94%+ | Topo de linha, para PCs profissionais |

---

 **Certificação Cybenetics**

A **Cybenetics** é uma empresa independente que realiza **testes mais rigorosos** do que o 80 Plus.

| Nível | Faixa de Eficiência | Observação |
|--------|----------------------|-------------|
| **Bronze** | Boa eficiência | Testes mais detalhados |
| **Silver** | Melhor controle de ruído e eficiência |
| **Gold** | Excelente performance |
| **Platinum** | Muito eficiente |
| **Titanium** | Extremamente eficiente |
| **Diamond** | Nível máximo, raríssimo |

💡 **Dica:** Se a fonte tiver **certificação Cybenetics**, é um bom sinal de **alta qualidade e confiabilidade.**

---

 ⚙️ Eficiência Ideal

- A fonte tem **melhor eficiência quando trabalha em cerca de 50% da carga total.**
  - Exemplo: uma **fonte de 600W** é mais eficiente quando o PC consome cerca de **300W**.  
- Isso aumenta a **vida útil**, reduz o **ruído da ventoinha** e **diminui o consumo de energia.**

---

 ❗ Evite Fontes Genéricas

Fontes sem certificação e com materiais de baixa qualidade podem:
- Superaquecer e queimar componentes;
- Fornecer tensão instável;
- Reduzir o desempenho geral do PC.

🔌 **Sempre opte por marcas conhecidas e certificadas.**

---

 🧠 Dica Final

- Escolha **fontes de 80 Plus Bronze ou superior**;  
- Prefira **Full Range (automáticas)**;  
- E sempre verifique o **selo de certificação** (80 Plus ou Cybenetics) antes da compra.
- E calcule a potência ideal no site:  
  👉 [https://pc-builds.com/pt/power-supply-calculator](https://pc-builds.com/pt/power-supply-calculator)

---

 🧩 Formatos de Fonte

| Tipo | Tamanho | Características |
|------|----------|------------------|
| **SFX** | Menor | Ideal para gabinetes compactos (mini-ITX) |
| **SFX-L** | Média | Um pouco maior que a SFX, mais silenciosa |
| **ATX** | Padrão | Mais comum em gabinetes médios e grandes |

💡 *O formato não altera o desempenho, apenas o tamanho físico e o tipo de gabinete compatível.*

---

 🧮 Calculadora de Potência Recomendada

Antes de comprar uma fonte, calcule o **consumo total (Watts)** do seu computador.

🔗 **Site recomendado:** [PC-Builds Power Supply Calculator](https://pc-builds.com/pt/power-supply-calculator)

💡 Dica: sempre compre uma fonte **com pelo menos 20% a mais** de potência do que o necessário — isso garante **folga e estabilidade** no sistema.
 
---

# Gabinete

O **gabinete** é a estrutura que abriga todos os componentes do computador, como a placa-mãe, fonte, armazenamento e ventoinhas.  
Além da aparência, ele influencia **na refrigeração, organização dos cabos e compatibilidade** dos componentes.

---

⚙️ Cuidados e Recomendações

- 🔍 **Verifique sempre o tamanho dos componentes** (placa-mãe, placa de vídeo, fonte e cooler) antes da compra.  
- 🧊 **Um gabinete maior** costuma oferecer:
  - Melhor **fluxo de ar** (refrigeração);
  - Mais **espaço interno** para upgrades futuros;
  - Instalação mais **fácil e organizada**.

---

 🧩 Tamanhos de Gabinete

| Tipo | Compatibilidade | Tamanho da Placa-Mãe | Indicado para |
|------|------------------|----------------------|----------------|
| **Mini Tower** | Pequeno | Mini-ITX / Micro-ATX | PCs básicos ou compactos |
| **Mid Tower** | Médio | ATX / Micro-ATX / Mini-ITX | Padrão mais comum |
| **Full Tower** | Grande | E-ATX / ATX | PCs potentes e com refrigeração avançada |

---

 💡 Observações

- **OBS 1:** Sempre verifique o **comprimento máximo da placa de vídeo** e a **altura do cooler do processador**.  
- **OBS 2:** É **recomendado comprar um gabinete grande**, especialmente se pretende fazer upgrades ou usar refrigeração líquida no futuro.

---

# Cooler

O **cooler** é o responsável por **resfriar o processador (CPU)**, evitando o superaquecimento e mantendo o desempenho estável durante o uso do PC.

---

 💧 Tipos de Cooler

 🌀 **Air Cooler**
- Utiliza **ventoinhas (fans)** e **dissipadores de alumínio ou cobre** para remover o calor.  
- Faz **mais barulho**, mas é **fácil de instalar** e **requer menos manutenção**.  
- Geralmente **menor** e **mais barato**.

**Vantagens:**
- Instalação simples.  
- Boa durabilidade.  
- Custo-benefício.

**Desvantagens:**
- Pode gerar mais ruído.  
- Ocupa espaço próximo da memória RAM.

---

 💦 **Water Cooler**
- Usa **líquido refrigerante** e uma **bomba d’água** para resfriar o processador.  
- É **mais silencioso** e **eficiente**, ideal para **processadores potentes**.  
- Costuma ser **maior** e exige **instalação mais cuidadosa**.

**Vantagens:**
- Maior eficiência térmica.  
- Visual mais limpo e moderno.  
- Menos ruído (em modelos de qualidade).

**Desvantagens:**
- Preço mais alto.  
- Risco mínimo de vazamento.  
- Requer mais espaço no gabinete.

---

 ⚙️ Observações
- **Water Cooler** → esfria com **água**, **silencioso**, mas **maior**.  
- **Air Cooler** → esfria com **vento**, **mais barulhento**, porém **compacto**.  
- **Mantenha o cooler limpo** e verifique periodicamente a **temperatura do processador**.

---

# OS (Ordem de Serviço)

A **OS** é um documento essencial no atendimento técnico, usado para **registrar todas as informações** sobre o serviço realizado em um computador ou equipamento.

---

 📋 Função da OS
- Registrar o **estado do equipamento** no momento da entrega.  
- Descrever **defeitos relatados pelo cliente**.  
- Especificar **procedimentos realizados** e **peças trocadas**.  
- Servir como **comprovante de serviço** e **proteção legal** para o técnico e o cliente.

---

 🧠 Importância
- Evita **mal-entendidos** sobre danos, defeitos ou componentes.  
- Garante **transparência e confiança** no serviço prestado.  
- Facilita o **controle e histórico de manutenção** do equipamento.

---

 🛠️ Dica
> Sempre anote **cada detalhe da máquina do cliente** — marca, modelo, número de série, componentes e condições físicas.  
> Isso evita **problemas futuros** e demonstra **profissionalismo**.

---

# Sistema Operacional

O **Sistema Operacional (SO)** é o software que gerencia todo o hardware do computador e permite que o usuário interaja com ele.  
Os mais comuns atualmente são o **Windows** e o **Linux**.

---

 🪟 Instalação do Windows

Ao instalar o Windows em um PC do cliente:

- **Não baixe o ISO diretamente.**  
  Use a ferramenta oficial **“Criar Mídia do Windows”** (Media Creation Tool).
- Utilize um **pen-drive compatível** (8GB ou mais) e crie a mídia de instalação.
- Configure o **pen-drive como prioridade de boot** na BIOS/UEFI.
- O arquivo **ISO** é uma imagem de CD usada apenas se for gravar em disco.

---

 ⚙️ Tipos de Sistema

| Tipo | Indicação |
|------|------------|
| **32 Bits (x86)** | PCs antigos, com até 4GB de RAM |
| **64 Bits (x64)** | PCs modernos, suporta mais de 4GB de RAM |

---

 🔧 Drivers

Os **drivers** são programas que fazem o sistema operacional **reconhecer e controlar** os componentes do computador, como:

- Placa de vídeo  
- Processador  
- Teclado  
- Placa de rede  
- Áudio e outros periféricos

---

 🧩 Verificação de Drivers

Para verificar se há drivers ausentes ou com erro:

1. Abra o **Gerenciador de Dispositivos**.  
2. Procure por **ícones de exclamação amarela (⚠️)** — indicam problemas.  
3. Se houver, instale o driver correto pelo site oficial do fabricante ou via **Windows Update**.

---

 💡 Dica
> Sempre instale os drivers mais recentes e originais do fabricante da placa-mãe ou do componente.  
> Isso melhora o **desempenho**, a **estabilidade** e evita **conflitos de hardware**.

---

# Drivers

 🔧 O que são drivers?
Drivers são programas responsáveis por fazer o Windows **entender e controlar o hardware** do computador.

Eles informam ao sistema operacional como cada componente deve funcionar, como por exemplo:
- Placa de vídeo  
- Processador  
- Placa-mãe  
- Teclado  
- Mouse  
- Impressora  
- Placa de som  
- Placa de rede  

Sem o driver correto, o Windows **não sabe usar o hardware** da forma adequada.

---

 🧐 Como saber se o driver está faltando?

1. Abra o **Gerenciador de Dispositivos**:

 ---

# VLAN Comandos Cisco Packet Tracer

VLAN ADM 10
VLAN EDU 20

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