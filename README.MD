# O Guia Turístico Preguiçoso

Roteamento de baixo esforço físico em Ouro Preto (MG) com A\* e uma heurística que combina
distância e desnível.

Projeto desenvolvido na disciplina de Inteligência Artificial da UFOP, aplicado à mobilidade
urbana em relevo acidentado, com a cidade histórica de Ouro Preto como estudo de caso.

## Sobre o projeto

Sistemas de GPS tradicionais otimizam distância ou tempo. Em uma cidade de ladeiras, o caminho
mais curto costuma ser o mais cansativo. O Guia Turístico Preguiçoso busca o roteiro entre os
pontos turísticos que exige **menos esforço físico**, mesmo que isso signifique caminhar um
pouco mais no plano.

O trabalho compara o Dijkstra com três configurações do A\* sobre o mesmo grafo.

## O grafo

15 pontos turísticos de Ouro Preto (igrejas, museus, minas, praças e mirantes), com latitude,
longitude e altitude, e 210 arestas direcionadas com a distância em metros.

A altitude varia de 814 m (Mina da Passagem) a 1264 m (Parque das Andorinhas): é esse desnível
que torna o problema interessante.

## Como o esforço entra na conta

**No custo real do caminho.** Cada metro de subida entre dois pontos custa como 20 metros
planos. Descida não conta:

```
custo(u, v) = distancia(u, v) + 20 * max(0, altitude(v) - altitude(u))
```

**Na heurística.** O parâmetro α define o perfil do usuário, entre a distância que falta e a
subida que falta:

```
h(n) = α * max(0, altitude(destino) - altitude(n)) + (1 - α) * haversine(n, destino)
```

| α | Perfil | O que guia a busca |
|---|---|---|
| 0,0 | "atleta" | só a distância em linha reta |
| 0,5 | híbrido | metade de cada |
| 1,0 | "morrofóbico" | só o desnível até o destino |

A distância em linha reta usa a fórmula de Haversine, que considera a curvatura da Terra.

## Resultados

Todas as 210 rotas possíveis entre os 15 pontos, com fator de subida 20:

| Métrica | Resultado |
|---|---|
| Rotas avaliadas | 210 |
| Rotas em que ao menos uma configuração do A\* trocou o caminho mais curto por outro mais longo | **46 (21,9%)** |
| Dessas, as que de fato subiram menos | **38** |
| Nós visitados em média: Dijkstra | 15,0 |
| Nós visitados em média: A\* com α = 0 | 5,0 (**66% menos**) |
| Nós visitados em média: A\* com α = 0,5 | 6,3 (58% menos) |
| Nós visitados em média: A\* com α = 1 | 7,4 (51% menos) |

Ou seja: o desvio pelo plano aconteceu em cerca de um quinto das rotas, e na maioria delas
(38 de 46) ele realmente reduziu a subida acumulada. Nas 8 restantes o caminho ficou mais longo
sem economizar subida — são rotas em que a penalidade mudou a ordem de exploração sem trazer
ganho.

O A\* visita bem menos nós que o Dijkstra, como esperado de uma busca informada, mas o ganho de
tempo não aparece neste grafo: com 15 vértices, calcular a heurística custa mais do que os nós
que ela poupa. A vantagem do A\* apareceria em um grafo grande.

## O que não ficou correto

Levantei estes pontos ao reexecutar o projeto, e eles continuam em aberto:

- **A heurística não é admissível em 10 das 210 arestas**, nas quais a distância registrada é
  menor que a linha reta entre os extremos. Onde isso acontece, o A\* pode devolver caminho
  subótimo. Medindo contra o ótimo real: α = 0 saiu do ótimo em 9 das 210 rotas, α = 0,5 em 2,
  e α = 1 em nenhuma.
- **O fator 20 e os valores de α são escolhas minhas**, não calibradas com medida de esforço de
  ninguém. Trocar o fator muda quantas rotas divergem: com fator 5 são 42 rotas; com 20, 46;
  com 50, 47.
- A implementação do Dijkstra percorre o conjunto aberto em busca linear, em vez de usar uma
  fila de prioridade. Funciona neste tamanho, mas não é a implementação eficiente.

## Tecnologias

- Python 3
- pandas (manipulação de dados), Matplotlib (visualização) e `heapq`
- Google Colab

## Como executar

[Abrir o notebook do projeto no Colab](https://colab.research.google.com/drive/14A1cweYDydJcqh8tdiphCxkmyXRosfhp?usp=sharing)

O notebook baixa `vertices.xlsx` e `arestas.xlsx` do repositório
[tpIA_OuroPreto](https://github.com/AlefeTonidandel/tpIA_OuroPreto), escreve os módulos
`ambiente.py`, `agentes.py`, `relatorios.py` e `main.py` e roda a comparação completa.

## Autoria

Álefe Tonidandel, na disciplina de Inteligência Artificial da UFOP.
