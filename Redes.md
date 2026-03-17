# Spanning Tree Protocol (STP)

## O que é

O **Spanning Tree Protocol (STP)** é um protocolo usado em switches para **evitar loops em redes Ethernet**.

---

## Por que é importante

Quando existem vários caminhos entre switches, podem ocorrer **loops de rede** (dados circulando sem parar).

Isso pode causar:

- Congestionamento da rede  
- Pacotes duplicados  
- Queda de desempenho  

O STP resolve isso **bloqueando caminhos redundantes**, mantendo apenas um caminho ativo.

---

## Como funciona (simples)

O STP organiza a rede como uma **árvore**, onde:

- Um switch é eleito como **Root Bridge** (principal)  
- É definido o **melhor caminho até ele**  
- Caminhos extras são **bloqueados** para evitar loops  
- Se o caminho principal falhar, um **caminho alternativo é ativado automaticamente**

---

## Analogia simples

Imagine várias ruas ligando dois pontos:

- Se todas ficarem abertas, pode gerar **trânsito em círculo**  
- O STP “fecha” algumas ruas para organizar o fluxo  
- Se a principal fechar, outra é aberta automaticamente  

---

## Vantagens

- Evita loops na rede  
- Mantém a estabilidade  
- Permite caminhos de backup (redundância)  

---

## Desvantagem

- Pode levar alguns segundos para se reorganizar após uma falha  

---

## Conclusão

O **STP** é essencial em redes com vários switches, pois **organiza os caminhos e evita loops**, garantindo que os dados trafeguem corretamente.