# Análise Estruturada

- Especificação funcional

## Modelos de Análise

### Modelo Essencial

- Indica o que o sistema deve fazer e que dados necessita para satisfazer os requisitos do utilizador. Define o sistema num ambiente ideal, ou seja, não há limitação ou restrição técnica

- Vantagens: 
    - ganhar tempo, visão dinamica de todos o sistema
    - facilitar a identificação das fnuções
    - facilitar a cosntrução
    - dericar soluções

### Modelo de implementação

Apresenta a solução de implementação do sistema ideal, definindo os limites de automatização, as interfaces do utilizador com o sistemas e algumas caracteristicas do sistema. Há descrição do contexto do sistema

#### Descrição da função do sistema

Propósito do sistema, voltada para os que não estão envolvidos com o desenvolvimento direto do sistema. Composto por uma ou mais sentenças (e.g: Propósito é gerir todos os detalhes dos pedidos, envios e cobrança)

#### Diagrama de contexto

Entidades externas (terminators), ficheiros ou bases de dados compartilhados entre o sistema e o ambiente, interface entre o sistema e o ambiente, dados que o sistema recebe do ambiente, dados que o sistema envia para o ambiente e um processo que representa o sistema.

<img src="diagrama_de_contexto.png"></img>

#### Lista de Eventos

Mostra todos os estimulos que ocorrem a partir do ambeinte e aos quais o sistema deve responder. Construção de uma lista de eventos: identificação dos eventos do ponto de vista do ambiente, exminar cada entidade externa e verificar os efeitos de suas ações no sistemas, incluir situações de exceção, construída antes ou depois do diagrama de contexto

<table>
<thead>
<tr><th>Evento</th><th>Descrição</th></tr>
</thead>
<tbody>
<tr><td>Orientados a fluxo</td><td>transportam dado</td></tr>
<tr><td>Temporal</td><td>quando ocorrem periodicamente, regrados por horários específicos</td></tr>
<tr><td>Condicionais</td><td>quando acontecem devido à verificação de uma condição pelo sistema</td></tr>
<tr><td>Controle</td><td>assíncrono, imprevisíveis, mais utilizados em sistemas d etempo real, sinalizar o sistema quando uma ação imediata é necessária</td></tr>

</tbody>
</table>
        - Orientados a fluxo: transportam dado.
            - originam pelo menos um fluxo de entrada, podem o unão gerar fluxo de saída
        - Temporal: quando ocorrem periodicamente, regrados por horários específicos
            - não original flxo de entrada
        - Condicionais: quando acontecem devido à verificação de uma condição pelo sistema.
        - controle: assíncrono, imprevisíveis, mais utilizados em sistemas d etempo real, sinalizar o sistema quando uma ação imediata é necessária

  

### Modelo Compotamental

- Descreve as ações que o sistema deve realizar para responder os eventos definidos no modelo ambienteal

#### Diagrama de fluxo de dados (DFD)
        - modelo que permite representar o sistema como uma rede de processos, salientandos as funções que precisam ser implementadas e aos fluxos dados manipulados por estas funções
        - nomes significativos para processos, fluxos, entidades e depositos
        - certificar internamente consistente (DFD e diagrama de contexto)
        - Um processo -> um evento da lista de eventos
        - Nivelação: 7 +- 2 (regra de Miller)
            - Nivel simples: 2 a 3 niveis.
            - Médio porte: 3 a 6 níveis.
            - Grande porte: 5 a 8 níveis.

##### Processo
- é uma Função e/ou transformação
- transforma entradas em saídas
nome: numeração + verbo + pbjeto

##### Fluxo
- usado para descrever movimento de informção de um componente do sistema para outro
- fluxo de diálogo
- fluxo divergente

##### Depósito de dados

- usado para armazenar

##### Entidades 

- identificação da entidade externa ao sistema


#### Dicionário de Dados (DD)

- descreve o significado dos fluxos e depositos
- descreve a composição de dados
- descreve o relacionamento entre depoisito de dados
- escpeficiar unidades 

##### Notação

- = é composto por
- + e
- () opcional
- {} interação
- [] selecionar uma das várias alternativas
- ** comentário
- @ chave de um depósito
- | separa alternativas quando se usa []

#### Diagrama Entidade-Relacionamento (DER)

- Focalizar relacionamento entre entidade de dados.
- Identificador de supertipo / subtipo.
- Tipo objeto: caixa retangular, repsenta coleção ou conjunto de objetos do mundo real, instancios do tipo, cada objeto desempenha um papel no sistema
- Relacioamento: losango, representa um conjunto de conexões entre objetos (unários, binários, ternários)
- Cardinalidade: numero de objetos de cada tipo objeto que partiipa no relaciomaneot
    - cada instancia tem relacionamento com quantas instancia 
    - EP
    - DTE
