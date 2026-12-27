---
navigation:
  title: Requisitor ME
  icon: requester
  position: 100
item_ids:
  - merequester:requester
  - merequester:requester_terminal
---

# Requisitor ME

<Row>
  <ItemImage id="requester" scale="3"/>
  <ItemImage id="requester_terminal" scale="3"/>
</Row>

Um mod complementar que permite manter itens e fluidos em estoque no seu [Sistema ME](ae2:getting-started.md#your-very-first-me-system).
<br/>

## Primeiros Passos

Para começar, coloque um <ItemLink id="requester"/> e conecte-o à sua rede. Ele precisa estar na mesma rede em que fica a sua
[Fabricação Automática](ae2:ae2-mechanics/autocrafting.md), ou seja, a que contém as suas
[CPUs de Fabricação](ae2:ae2-mechanics/autocrafting.md#the-crafting-cpu) e cada <ItemLink id="ae2:pattern_provider"/>.

<RecipeFor id="requester"/>

Para que o <ItemLink id="requester"/> funcione, os itens ou fluidos que você quer manter em estoque precisam ter um padrão e também
poder ser fabricados quando você mesmo os solicita. Ele automatiza apenas a solicitação. A fabricação fica por conta do
[Sistema ME](ae2:getting-started.md#your-very-first-me-system).
<br/>

<FloatingImage src="assets/gui.png" align="right"/>

## Configuração

Ao abrir o <ItemLink id="requester"/> pela primeira vez, você verá uma visão geral das configurações de requisição. A quantidade de
espaços de cada bloco pode ser ajustada na configuração do mod. Cada linha da interface representa uma requisição.
<br/>

### Botão de Ativação

A caixa de seleção à esquerda ativa ou desativa a requisição configurada naquela linha. Quando uma requisição está desativada, nenhuma
verificação é feita e o estoque dela não é mantido.<br/>
Isso serve para desativar temporariamente uma requisição ou para impedir que o <ItemLink id="requester"/> inicie fabricações enquanto
você ainda está mudando uma linha.
<br/>

### O que Estocar

Na segunda coluna, você define o que quer manter em estoque. Os espaços são apenas ilustrativos e não guardam itens de verdade. Ao
arrastar um item até o espaço, use o clique direito para definir a quantidade como 1 ou o clique esquerdo para usar a quantidade da pilha
que você está arrastando. Ao arrastar um balde com fluido, use o clique direito para definir o fluido contido ou o clique esquerdo para
definir o próprio balde. Você também pode usar Shift + clique nos itens para definir o tipo rapidamente. Se não tiver o item desejado no
inventário, arraste-o de um dos visualizadores de receitas compatíveis com o Applied Energistics.
<br/>

### Quantidade para Estocar

O campo Quantidade para estocar indica quanto manter em estoque. Defina primeiro o que estocar e depois digite o valor desejado. Em
requisições que não são de itens, o campo se adapta ao tipo. Por exemplo, ele mostra um `B` para indicar baldes de fluido.<br/>
Quando o estoque atual fica abaixo da quantidade definida, o <ItemLink id="requester"/> solicita mais.
<br/>

### Tamanho do Lote

O campo seguinte define o tamanho do lote que será solicitado quando o estoque atual ficar abaixo do limite definido no campo Quantidade
para estocar.<br/>
Isso ajuda a aliviar as [CPUs de Fabricação](ae2:ae2-mechanics/autocrafting.md#the-crafting-cpu) e as máquinas usadas na fabricação,
pois a quantidade inteira é solicitada de uma vez, e não em várias fabricações separadas.
<br/>

### Botão de Enviar

Para aplicar as mudanças, digite os valores desejados nos campos Quantidade para estocar e Tamanho do lote e aperte Enter ou clique no
botão de enviar, à direita da linha atual. Clicar em qualquer outra linha faz os valores voltarem ao estado anterior.
<br/>

### Barra de Estado

A barra abaixo dos campos e do botão de enviar mostra o estado atual da requisição.
<br clear="all" />
<br/>

## Estados

Estes são os estados mostrados na barra de cada requisição.
<br/>

### Cinza - Vazio

A linha está desativada ou nada foi definido para estocar.
<br/>

### Verde - Inativo

A quantidade desejada já está em estoque ou não há padrão para a requisição configurada.
<br/>

### Vermelho - Ingredientes Ausentes

Faltam no sistema os ingredientes necessários para iniciar a fabricação. Ela continua assim que houver ingredientes suficientes no
sistema.
<br/>

### Amarelo - Fabricando

A requisição está sendo fabricada. O requisitor está esperando a fabricação terminar.<br/>
Enquanto este estado estiver ativo, as configurações da requisição no <ItemLink id="requester"/> ficam bloqueadas e não podem ser mudadas.
<br/>

### Roxo - Exportando

O <ItemLink id="requester"/> recebeu todos os resultados da fabricação e está tentando exportá-los para o sistema de armazenamento.<br/>
Este estado normalmente não aparece. Se ele durar muito, é porque não há espaço suficiente no seu sistema de armazenamento.
<br/>

### Aparência do Bloco

Se alguma requisição de um <ItemLink id="requester"/> estiver em um estado diferente de inativo ou vazio, a aparência do bloco muda.

<Row>
  <Column>
    Inativo
    <BlockImage id="requester" scale="3" p:active="false"/>
  </Column>
  <Column>
    Ativo
    <BlockImage id="requester" scale="3" p:active="true"/>
  </Column>
</Row>
<br/>

## Terminal

O mod também traz um novo terminal, o <ItemLink id="requester_terminal"/>. Com ele, você acessa todos os blocos de
<ItemLink id="requester"/> da mesma rede a partir de um ponto central.

O terminal tem os mesmos recursos do <ItemLink id="ae2:pattern_access_terminal"/> e permite procurar uma requisição específica.
Como todo <ItemLink id="requester"/> tem o mesmo nome por padrão, todas as requisições são agrupadas sob o mesmo título. Se quiser um
grupo separado no <ItemLink id="requester_terminal"/>, renomeie o bloco em uma bigorna ou com a <ItemLink id="ae2:name_press"/>.
