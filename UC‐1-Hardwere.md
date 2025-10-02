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

## Placa de Vídeo NVIDIA

N - Super - TI

## Placa de Vídeo AMD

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

 ## MEMORIA RAM

a memoria ram serve para carregar o que está sendo usando no PC

memoria virtual: é quando você ultrapassa o maximo de GB na memoria ram, é um processo que a memoria libera espaço transferindo GB para o HD (isso causa Lentidão no PC)

Quando o PC Tem grafico integrado parte da memoria vai para o Grafico integrado

Rank: Rank 2 são as memorias que tem chips nos dois lados do encache da memoria, Rank 1 são as memorias que tem chip só de um lado (Rank 1 é melhor que Rank 2)

Dual Channel: serve para duas memorias trabalharem ou mesmo tempo 

OBS: se uma das memorias ter mais frequencia que a outra a maior vai diminuir a frequencia para se igualar com a menor 

OBS: recomendado usar 1 memoria somente se decidir econimizar ou se for comprar um na hora e outro quando conseguir o dinheiro

