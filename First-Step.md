# Etapa 1 - Preparação dos dados
### Arquivo em:  https://github.com/arthurrioo/datamining/blob/35051dc431d52756e49f04763f3e9a4e7c5b485c/Py%20Files/PreparacaoDados.py

Bom dia, Leitores,

Nossa primeira etapa deste projeto foi definir as bases que usaremos, juntamente à algumas análises previas para determinarmos se este arquivo é bom para trabalharmos.

## Base de dados

Pegamos nossa base do http://comexstat.mdic.gov.br/en/home onde encontramos a base dos dados se encontrando neste link do Gov.br https://www.gov.br/produtividade-e-comercio-exterior/pt-br/assuntos/comercio-exterior/estatisticas/base-de-dados-bruta

<div class="page" title="Page 2" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><div class="layoutArea"><div class="column"><p><span style="font-size: 11pt; font-family: Arial; font-weight: 700;">Tipos de dados neste arquivo</span></p></div></div>

COLUNA | Descrição da coluna
-- | --
ANO | Ano em que os dados foram resgatados (2022)
MES | Mês (em números) emq que os dados foram contabilizados
NCM (código do petróleo) | Código do lote do petróleo
PAIS DE DESTINO | Código do país em que o petróleo será exportado.
QUANTIDADE | Quantidade de petróleo exportado em KG.
KG_LIQUIDO | Quantidade em Barris do petróleo exportado.
VALOR_USD | Valor em dólares que o óleo bruto de petróleo foi comercializado.
UF_ORIGEM | O estado que fez a exportação

</div>

## Descrição de cada passo

Aqui vai uma descrição mais aprofundada de cada passo que tomamos, desnecessário se quiser apenas entender o projeto, recomendo seguir para o proximo bullet

Vale ressaltar que estávamos lidando com uma base apenas de 2022

Ao pegarmos a base de dados de toda exportação do Brasil, se trata de uma base supercompleta de toda exportação feita, todos os países de destino, mas como apenas estaremos analisando petróleo, filtramos os códigos de petróleo. Também vimos que precisávamos excluir algumas colunas desnecessárias, como código numérico da Unidade Federativa (estados do Brasil), não havia necessidade desta coluna, dado que havia uma coluna seguinte com a abreviação do estado, também apagamos a coluna que destacava qual via que era exportado, por se tratar de uma coluna inteiramente com um único dado (o numero 1). Em seguida apenas “limpamos” os nomes das colunas da BD. Confirmamos no fim que todas as colunas estavam numéricas, exceto os nomes dos Estados brasileiros, o que usaríamos depois para nossas análises.

Na base temos o mês de quando foi feita a exportação, o pais de destino junto ao estado de origem, e por fim temos a quantidade, o peso liquido e valor cheio de exportado.

Quando fomos analisar os dados, percebemos que aqueles números todos bagunçados seria difícil de analisar, então fizemos uma tabela que chamamos de Valor Summary, onde obtivemos, separados pelos meses, os diferentes sumários dos valores exportados, como a media mensal, o valor mínimo vendido – para entendermos quando há pequenas exportações, e assim calcularmos a sazonalidade – entre outros valores que achamos necessários para nossa análise futura, dado que esta é nossa primeira preparação dos dados e das tabelas necessárias.

Por se tratar de valores úteis para visualização, colocamos esta tabela em um gráfico de linha, ou seja, gráfico de tendência, durante os meses:
<img width="438" alt="image" src="https://github.com/arthurrioo/datamining/assets/92532156/fc9aa7bf-569f-4974-b0e4-dd09926523a3">


Vemos com este gráfico a dispersão dos dados em função dos meses, e podemos concluir que nos meses de abril e outubro a exportação tem uma leve baixa, enquanto nos meses de novembro e dezembro, tem seu pico estável

Ao analisarmos os dados, utilizamos de duas tabelas, a primeira distinguindo quanto foi exportado (total por mês) para cada país de destino, análise que iremos complementar futuramente com dados da OPEP para analisarmos o Trade Balance entre estes países. Um adendo é que a coluna de país de destino traz o código do país, que iremos mudar de código numérico para o nome texto do país.

Este código de países é algo que futuramente iremos nomear corretamente, porém percebemos com esta tabela quais países importam mais nos respectivos meses

A segunda tabela dinâmica se trata de entender do valor exportado, mas desta vez do UF de origem, para entendermos de mês a mês, como fica distribuída por origem, iremos utilizar isso futuramente para visualizarmos se a situação econômica do UF é um fator afetante.

Por fim, utilizamos a tabela agrupada de summary para criarmos uma relação de mínimo e máximo exportado por mês, novamente para podermos entender e analisar as tendências e sazonalidades, ficando assim no gráfico

O primeiro fizemos de linha, mas não ajudou muito além de vermos a disparidade que temos entre máximo e mínimo, então criamos o segundo que nos ajudou a ver a densidade, ou amplitude entre seus próprios valores, ambos numa escala de Centena de Milhão

Com este combo de gráficos obtemos duas informações, a primeira sendo que os valores máximos têm maior variação entre seus valores, podemos inferir isso com base nos dois pontos de sela. O segundo é das densidades dos valores, vemos uma dispersão de densidade menor entre o valor máximo, ou seja, mesmo que a variação seja alta, os valores continuam em um padrão. Já o valor mínimo, como vemos na tabela acima, de 4 até 37 milhões.

## Conclusão

Vimos que esta base é uma bem completa, com dados quantitativos e qualitativos, também concluindo que poderemos tratar esta tabela como dados não supervisionados, por se tratar de dados fáceis de serem agrupados para analisarmos tendências.

Às etapas a seguir, iremos utilizar dados mais completos, de mais anos em mente.

É isso por esta etapa, agradeço seu tempo de leitura!