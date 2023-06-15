A linguagem define não apenas elementos estáticos como Alfas e Produtos de Trabalho, mas também estados associados a eles, ela pode ser usada não apenas para expressar descrições de métodos estáticos, mas também semântica dinâmica. Usando os Estados Alfas individuais e seus Produtos de Trabalho constituintes, o estado geral de um empreendimento de engenharia de software pode ser expresso. Com base nisso, a semântica denotacional pode ser definida para uma função que apoia uma equipe na execução de um empreendimento de engenharia de software, usando o estado atual e uma especificação do estado desejado para criar uma lista de “coisas a fazer” de atividades a serem executadas. executado pela equipe.

Em um empreendimento grande ou complexo, esta função pode ser fornecida por uma ferramenta especializada. Em empreendimentos menores, onde a sobrecarga de suporte de ferramenta não pode ser justificada, a função representa uma receita manual que pode ser seguida para determinar a orientação sobre como proceder.

# Especificação Técnica
Essa especificação é construída usando uma combinação de três técnicas diferentes: um <b>metamodelo</b>, uma <b>linguagem formal</b> e uma <b>linguagem natural</b>. O <b>metamodelo</b> expressa a sintaxe abstrata e algumas restrições nas relações estruturais entre os elementos. Um invariante é fornecido para cada elemento que, juntamente com as restrições estruturais do metamodelo, fornece as regras de boa formação da linguagem (a semântica estática). As invariantes e algumas operações adicionais são declaradas usando a Object Constraint Language (OCL) como a linguagem formal usada neste documento. A <b>composição dos elementos</b>, bem como a <b>semântica dinâmica</b> são descritas usando linguagem natural (inglês) acompanhadas de definições formais usando o Vienna Development Method (Método de Desenvolvimento de Viena), quando apropriado.

Para fins práticos iremos nos deter na apresentação da linguagem com a semântica dinâmica, caso seja necessário maior detalhamento quanto a nossa apresentação neste Wiki sugerimos a leitura completa da descrição da linguagem a partir do item 9 (a partindo da página 83) da <a href="https://www.omg.org/spec/Essence/1.2/PDF">especificação do Essence 1.2</a>.

## Diferenças dos Meta Níveis
O metamodelo é baseado em uma técnica de especificação padrão usando quatro meta-níveis de construções (meta-classes).

Esses níveis são:
<ul>
  <li><b>Nível 3 – Meta-Language:</b>  a linguagem de especificação, ou seja, as diferentes construções usadas para expressar essa especificação, como “meta-classe” e “relacionamento dirigido por binário”.</li>
  <li><b>Nível 2 – Construct:</b>  os constructos da linguagem, ou seja, os diferentes tipos de constructos expressos nesta especificação, como “Alfa” e “Atividade”.</li>
  <li><b>Nível 1 – Tipo:</b>  os elementos de especificação, ou seja, os elementos expressos em kernels e práticas específicas, como “Requisitos” e “Encontrar Atores e Casos de Uso”.</li>
  <li><b>Nível 0 – Ocorrência:</b> as instâncias de tempo de execução, ou seja, são as representações de elementos da vida real em um esforço de desenvolvimento em execução.</li>
</ul>

## Formato de Especificação
Dentro de cada subcláusula, há primeiro uma breve descrição informal da finalidade dos elementos naquela camada de linguagem. Isso é seguido por uma descrição da sintaxe abstrata desses elementos juntamente com algumas das regras de boa formação, ou seja, a multiplicidade dos elementos associados. A sintaxe abstrata é definida por um modelo CMOF [MOF 2011], a mesma linguagem usada para definir o metamodelo UML. Cada construção de modelagem é representada por uma instância de uma classe ou associação MOF. Nesta especificação, este modelo é descrito por um conjunto de classes UML e diagramas de pacotes mostrando os elementos da linguagem e seus relacionamentos.

Após a sintaxe abstrata, há uma enumeração dos elementos em ordem alfabética. Cada conceito é descrito de acordo com:
<ul>
  <li>Cabeçalho é o nome formal do elemento de linguagem.</li>
  <li>Descrição é uma breve descrição informal do elemento. Este destina-se a ser uma referência rápida para aqueles que desejam apenas as informações básicas sobre um elemento.</li>
  <li>Generalizações listam cada um dos pais (superclasses) do elemento de linguagem, ou seja, todos os elementos para os quais ele possui generalizações.</li>
  <li>Atributos lista cada um dos atributos definidos para aquele elemento. Cada atributo é especificado por seu nome formal, seu tipo e multiplicidade. Isso é seguido por uma descrição textual do propósito e significado do atributo. Os seguintes tipos de dados para atributos são usados:</li>
    <ul>
       <li>String </li>
       <li>Booleano</li>
       <li>Inteiro</li>
       <li>Elemento Gráfico</li>
    </ul>
</ul>

Se o tipo de dados Integer for usado para limites inferiores ou superiores em classes que representam associações, somente valores positivos, 0 e -1 serão permitidos. Como na convenção usual, -1 representa um limite ilimitado nesses casos.
<ul>
  <li>As associações listam todas as extremidades da associação pertencentes ao elemento. Observe que esta subcláusula não lista as extremidades da associação de propriedade da associação. O formato das extremidades da associação de propriedade do elemento é o mesmo dos atributos descritos acima.</li>
  <li>Invariante descreve as regras de boa formação para o elemento. Estes são descritos principalmente com um texto informal e com expressões OCL.</li>
  <li>Operações adicionais descrevem quaisquer operações adicionais necessárias ao expressar as regras de boa formação. Estes são descritos principalmente com um texto informal e com expressões OCL. Esta subcláusula só está presente quando existem operações adicionais definidas.</li>
  <li>A semântica fornece uma descrição detalhada do elemento em linguagem natural.</li>
</ul>

## Notação Usada
As seguintes convenções são adotadas nos diagramas ao longo da especificação:
<ul>
  <li>Todos os nomes de metaclasses e nomes de classes começam com uma letra maiúscula.</li>
  <li>Uma associação com uma extremidade marcada por uma seta de navegabilidade significa que a associação é navegável na direção dessa extremidade. Uma extremidade de associação marcada com um ponto pertence ao elemento na extremidade oposta. Uma extremidade de associação não marcada com um ponto pertence à própria associação.</li>
</ul>

# Visão Geral do Conceito da Linguagem

Esta seção apresenta uma introdução narrativa aos elementos mais importantes da linguagem e ilustra sua semântica em um nível grosseiro.

A Figura 6 ilustra informalmente os principais elementos da linguagem e suas associações mais importantes. Os elementos centralizados na figura (ou seja, Alfa, Estado Alfa, Espaço de Atividade e Competência) são usados para descrever o conteúdo de um Kernel. Eles fornecem as coisas abstratas e essenciais para fazer, coisas para trabalhar e coisas para saber em empreendimentos de engenharia de software. Considera-se suficiente conhecer esses quatro elementos para poder falar sobre o estado, o progresso e a integridade de um empreendimento de engenharia de software.

Enquanto os elementos usados em um Kernel representam coisas abstratas, orientações concretas podem ser criadas por meio de Práticas adicionando elementos como os mostrados no lado direito da figura. Os Produtos de Trabalho representam as coisas concretas com as quais trabalhar, fornecendo evidências para os estados em que um Alfa está. Por exemplo, o código-fonte fornece evidências sobre se um componente está totalmente implementado ou apenas um esboço. As atividades fornecem orientação explícita sobre como produzir ou atualizar produtos de trabalho, o que eventualmente levará a mudanças de estado em alguns Alpha.

A semântica dinâmica da linguagem está relacionada com os estados e atividades alfa. Com base nos Estados em que um empreendimento está e nos Estados que uma equipe deseja alcançar em seguida, são derivadas as Atividades que conduzem o empreendimento em direção a esse objetivo.

<p align="center">
 <img src="https://github.com/lucascampello/EGG/assets/19650956/13c61239-7dd9-4b92-a4aa-060a083a7b8e" width="50%" alt="Visão Geral da Linguagem"> <br/>
 <b> Figura 6: Visão Geral da Linguagem </b>
</p>

Patterns (Padrões) e Resources (Recursos) são conceitos genéricos que podem ser anexados a qualquer elemento de linguagem. <b>Eles não são considerados pela semântica dinâmica da linguagem definida nesta especificação.</b> Exemplos de Recursos incluem modelos anexados a Produtos de Trabalho, scripts ou ferramentas anexadas a Atividades e materiais de aprendizagem ou testes anexados a Competências. Uma maneira simples e usual de adequar ou adaptar práticas predefinidas é adicionar recursos especializados ou substituir os existentes. 

# Sintaxe Gráfica

## Visão 1 : Alfas e Seus Estados 
 <ul>
   <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gr%C3%A1fica---Alfa" alt="Alfas">Alfas</a></li>
   <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gr%C3%A1fica---Estados" alt="Estados">Estados</a></li>
   <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gr%C3%A1fica---Kernel" alt="Kernel">Kernel</a></li>
   <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gr%C3%A1fica---Diagramas" alt="Diagramas">Diagramas</a></li>
   <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gr%C3%A1fica---Cart%C3%B5es" alt="Cartões">Cartões</a></li>
 </ul>

## Visão 2 : Sub-alfas e Produtos de Trabalho 
 <ul>
   <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gr%C3%A1fica-(Vis%C3%A3o-2)---Produto-de-Trabalho" alt="Produto de Trabalho">Produto de Trabalho</a></li>
   <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gr%C3%A1fica-(Vis%C3%A3o-2)-Conten%C3%A7%C3%A3o-Alfa" alt="Contenção Alfa">Contenção Alfa</a></li>
   <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gr%C3%A1fica-(Vis%C3%A3o-2)-Manifesto-do-Produto-de-Trabalho" alt="Manifesto do Produto de Trabalho">Manifesto do Produto de Trabalho</a></li>
   <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gr%C3%A1fica-(Vis%C3%A3o-2)-N%C3%ADvel-de-Detalhe" alt="Nível de detalhe">Nível de detalhe</a></li>
   <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gr%C3%A1fica-(Vis%C3%A3o-2)-N%C3%ADvel-de-Detalhe#level-of-detail-successor-associa%C3%A7%C3%A3o-de-n%C3%ADveis-de-detalhe" alt="Sucessor do nível de detalhe">Associação de Níveis de Detalhe</a></li>
   <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gr%C3%A1fica-(Vis%C3%A3o-2)-Pr%C3%A1tica" alt="Pratica">Prática</a></li>
   <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gr%C3%A1fica-(Vis%C3%A3o-2)-Diagramas" alt="Diagramas">Diagramas</a></li>
   <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gráfica-(Visão-2)-Cartões" alt="Cartões">Cartões</a></li>
 </ul>

## Visão 3 : Atividades e Espaços de Atividades
 <ul>
   <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gráfica-(Visão-3)-Atividade">Atividade</a></li>
   <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gráfica-(Visão-3)-Espaço-de-Atividade">Espaços de Atividade</a></li>
   <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gráfica-(Visão-3)-Associações-de-Atividades">Associações de Atividades</a></li>
   <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gráfica-(Visão-3)-Competência">Competências</a></li>
   <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gráfica-(Visão-3)-Nível-de-Competência">Níveis de Competências</a></li>
   <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gr%C3%A1fica-(Vis%C3%A3o-3)-Diagramas">Diagramas</a></li>
   <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gráfica-(Visão-3)-Cartões">Cartões</a></li>
 </ul>

## Visão 4: Padrões
 <ul>
    <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gráfica-(Visão-4)-Padrão">Padrão</a></li>
    <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gráfica-(Visão-4)-Associação-de-Padrões">Associações de Padrões</a></li>
    <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gráfica-(Visão-4)-Diagramas">Diagramas</a></li>
    <li><a href="https://github.com/lucascampello/EGG/wiki/Sintaxe-Gráfica-(Visão-4)-Cartões">Cartões</a></li>
  </ul>

<hr>

# Sintaxe Textual

Além da sintaxe gráfica há possibilidade de aliar ela a uma sintaxe textual para o Kernel e a Linguagem, descrevendo seu mapeamento de forma a validar a sintaxe abstrata anteriormente apresentadas. As regras da sintaxe textual são dadas no estilo BNF.

A sintaxe textual não especifica nenhuma regra para manipulação de arquivos. Especificamente, assume que tudo a ser expresso usando esta sintaxe é escrito em um único arquivo. No entanto, as implementações do analisador podem incluir recursos para mesclar arquivos antes da análise, a fim de lidar com conteúdos que são divididos em vários arquivos.

Referências entre elementos especificados na sintaxe textual podem ser feitas por meio de identificadores. Cada elemento que pode ser referenciado deve definir um identificador exclusivo. Todo elemento que deseja se referir a outro elemento pode usar esse identificador como referência. Os identificadores são exclusivos dentro da hierarquia de contenção. Usar um identificador fora da hierarquia de contenção requer prefixá-lo com os identificadores de seu(s) elemento(s) pai(s).

## Regras
<ul>
   <li><a href="Notações">Notações</a></li>
   <li><a href="">Elementos Base</a></li>
   <li><a href="">Grupos de Elementos</a></li>
   <li><a href="">Elementos do Kernel</a></li>
   <li><a href="">Elementos das Praticas</a></li>
   <li><a href="">Elementos Auxiliares</a></li>
</ul>

## Exemplos




<a href="https://github.com/lucascampello/EGG/wiki/Linguagem">:arrow_up_small: Voltar ao Topo </a>
***


