# Como o Dr. Destino venceria os Vingadores

Uma análise de redes sociais (Social Network Analysis) com os personagens da Marvel, feita em Python.

A pergunta é de vilão: **se eu fosse o Dr. Destino, quais 10 personagens eu deveria derrotar primeiro para deixar o resto dos heróis isolado?**

![A rede de alianças fortes antes e depois da derrota dos 10 alvos](figuras/antes_e_depois.png)

## A resposta curta

Considerando como aliança os pares que apareceram juntos em 25 quadrinhos ou mais, os 10 alvos são, nesta ordem:

1. Capitão América
2. Homem-Aranha
3. Thor
4. J. Jonah Jameson
5. Tocha Humana
6. Demolidor
7. Viúva Negra
8. Falcão
9. Wolverine
10. Gavião Arqueiro

Com eles fora, o maior grupo conectado da rede cai de 282 para 219 personagens. A comunidade do Homem-Aranha fica quase toda isolada, Vingadores e Asgard perdem entre um quarto e um terço dos membros, e os X-Men saem praticamente intactos.

## Os dados

- **327 personagens e 9.891 conexões.** Dois personagens estão conectados se apareceram juntos em pelo menos 5 quadrinhos, e o peso da conexão é o número de quadrinhos em comum.
- **Período:** de 1961 a cerca de 2000.
- **Conexão não é amizade.** Herói e vilão que se enfrentam muito também ficam conectados. Ser central nesta rede significa ter muita presença nas histórias.

A descrição original da base está em [`data/FONTE.md`](data/FONTE.md).

## O caminho da análise

| Notebook | O que faz |
|---|---|
| [`01_carregar_rede`](notebooks/01_carregar_rede.ipynb) | Lê os dados, limpa os nomes e monta a rede não-direcionada e ponderada. |
| [`02_lacos_fortes`](notebooks/02_lacos_fortes.ipynb) | Filtra as alianças fortes, calcula as métricas da rede (grau, clustering, distâncias) e encontra as comunidades com o algoritmo de Louvain. |
| [`03_alvos`](notebooks/03_alvos.ipynb) | Compara quatro estratégias de ataque e escolhe os 10 alvos. |
| [`04_visualizacao`](notebooks/04_visualizacao.ipynb) | Desenha a rede por comunidade, antes e depois do ataque. |

## Principais achados

**1. Na rede completa, o plano não funciona.** A rede é densa demais: 18,6% de todos os pares possíveis estão conectados. Derrotar os 10 personagens mais centrais não isola ninguém, e derrotar 60 também não.

**2. A maioria das conexões é fraca.** Metade tem 11 quadrinhos ou menos. Ficando só com as alianças de 25 quadrinhos ou mais, sobram 21% das conexões, e o personagem mediano cai de 41 conexões para 7 alianças. A rede continua quase inteira (282 personagens num grupo só), mas passa a depender de poucos laços.

**3. As comunidades são as franquias.** Sem nenhuma informação de equipe nos dados, o algoritmo de Louvain encontra 7 comunidades com modularidade de 0,435: X-Men, Vingadores, Homem-Aranha e Nova York, Quarteto Fantástico, Tropa Alfa e Novos Guerreiros, Asgard, e Hulk e Dr. Estranho.

**4. Recalcular a cada derrota é o que quebra a rede.** Quatro estratégias foram comparadas, sempre com 10 alvos:

| Estratégia | Maior grupo depois |
|---|---|
| Os 10 com mais alianças | 252 |
| Os 10 de maior intermediação, lista fixa | 246 |
| O líder de cada comunidade, mais 3 | 243 |
| Maior intermediação, recalculada a cada derrota | 219 |

**5. O conjunto importa mais que cada alvo.** Do quarto ao sétimo alvo quase nada acontece. No oitavo, 30 personagens se soltam de uma vez: o mundo do Homem-Aranha e do Demolidor em Nova York. Esse bloco tinha sete pontes para o resto da rede, e só se solta quando a última cai.

**6. O quarto alvo é um civil.** J. Jonah Jameson, o editor do Clarim Diário, é a segunda maior ponte de Nova York. Poupá-lo deixa o maior grupo em 250, e não em 219.

**7. Os X-Men resistem.** São a comunidade mais fechada, mas têm dez personagens com 10 ou mais alianças fora dela. Derrotar o Wolverine deixa nove pontes de pé.

**8. A melhor estratégia depende do número de alvos.** Com 7 alvos, derrotar o líder de cada comunidade é o que funciona melhor (248 contra 261 da intermediação recalculada). Com 10, a recalculada vence com folga.

**9. O núcleo da resposta não depende do corte.** Repetindo a análise com alianças de 20, 30 e 40 quadrinhos, seis nomes aparecem em todas as listas: Capitão América, Homem-Aranha, Thor, Tocha Humana, Demolidor e Viúva Negra.

## Limites

- O método de escolha dos alvos é uma heurística. Ele escolhe o melhor alvo a cada passo, o que não garante o melhor conjunto de 10.
- O corte de 25 quadrinhos é uma escolha. É o menor corte em que o ataque funciona com a rede ainda quase inteira, mas os quatro últimos nomes da lista mudam com ele.
- A base é um recorte dos 327 personagens mais conectados entre 6.486, e termina por volta de 2000.

## Como rodar

Precisa de Python 3.10 ou mais novo e do Jupyter (ou do VS Code com a extensão de notebooks).

```
pip install -r requirements.txt
```

Depois, abra os notebooks em ordem. O 02 grava `data/comunidades.csv`, que o 03 e o 04 usam, e o 04 grava as imagens em `figuras/`.

## Créditos

- Os dados vêm do [Marvel Chronology Project](http://www.chronologyproject.com/), de Russ Chappell, compilados em rede por Ricardo Alberich, Joe Miro e Cesc Rosselló no artigo ["Marvel Universe looks almost like a real social network"](https://arxiv.org/abs/cond-mat/0202174).
- O recorte de 327 personagens usado aqui é o do repositório [sample-social-network-datasets](https://github.com/melaniewalsh/sample-social-network-datasets), de Melanie Walsh.
- Análise feita por Eduardo Lima Costa como exercício de Social Network Analysis.
