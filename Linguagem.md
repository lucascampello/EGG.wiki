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
### Alphas (Alfas)
  Um Alfa é visualizado pelo seguinte símbolo, contendo o nome do Alfa ou com o nome do Alfa colocado abaixo do símbolo:
<p align="center">
 <img src="https://github.com/lucascampello/EGG/assets/19650956/72d804c9-4b8c-4272-a38a-9c6c2ab5d036" width="35%" alt=""> <br/>
 <b> Figura 7: Representação visual da Linguagem para o elemento Alfa </b>
</p>

**Style Guidelines (Diretriz de Estilo):**
<ul>
  <li>Centralize o nome do Alfa em negrito, dentro do símbolo ou abaixo do símbolo.</li>
</ul>


### Associações Alfas
Uma Associação Alfa é visualizada por uma linha sólida conectando dois Alfas associados. A linha pode consistir em um ou mais segmentos conectados. A linha de associação é adornada com o nome da associação e, opcionalmente, com os limites inferior e superior dos alfas associados colocados próximo ao final da linha que conecta cada alfa.
<p align="center">
 <img src="https://github.com/lucascampello/EGG/assets/19650956/b03ba19d-4299-4161-9577-81098c3e7d6e" width="35%" alt=""> <br/>
 <b> Figura 8: Representação visual da Linguagem para as associações entre Alfas </b>
</p>

**Style Guidelines (Diretriz de Estilo):**
<ul>
  <li>Centralize o nome da <b>Associação Alfa</b> acima ou abaixo da linha de associação em face simples.</li>
  <li> Uma seta aberta <b>‘>’</b> ou <b>‘<’</b> ao lado do nome da associação e apontando ao longo da linha de associação indica a ordem de leitura e compreensão da associação. Esta ponta de seta é apenas para fins de documentação e não tem significado semântico geral.</li>
  <li>Se os limites inferior e superior forem incluídos, use a notação <b>“<limite inferior>..<limite superior>”</b> como por exemplo <b>“0..3”</b>; se o limite inferior e superior forem iguais, exclua o <b>“..”</b> e mostre apenas um dos limites. Deixe um valor limite de -1 implicar um <b>“número arbitrário de instâncias”</b> e denote isso como <b>“*”</b></li>
</ul>

<a href="https://github.com/lucascampello/EGG/wiki/Linguagem"> :arrow_up_small: Voltar ao Início do Tópico </a>
***

### Kernel (Kernel)
Um Kernel é visualizado por um hexágono contendo uma roda dentada contendo o nome do Kernel ou com o nome do Kernel colocado abaixo do símbolo.

<p align="center">
 <img src="https://github.com/lucascampello/EGG/assets/19650956/6c029baa-a137-4483-a85a-d13c8cb3551e" width="30%" alt=""> <br/>
 <b> Figura 9: Representação visual da Linguagem para o elemento Kernel</b>
</p>

**Style Guidelines (Diretrizes de estilo):**
<ul>
   <li>Centralize o nome do Kernel em negrito, dentro do símbolo ou abaixo do símbolo.</li>
</ul>

<a href="https://github.com/lucascampello/EGG/wiki/Linguagem"> :arrow_up_small: Voltar ao Início do Tópico </a>
***

### States (Estados)
Um Estado é visualizado por um retângulo com cantos arredondados contendo o nome do Estado.

<p align="center">
 <img src="https://github.com/lucascampello/EGG/assets/19650956/8f0d6510-1a14-4f53-808b-511b8acb463f" width="20%" alt=""> <br/>
 <b> Figura 10: Representação visual da Linguagem para um estado </b>
</p>

**Style Guidelines (Diretrizes de estilo):**
<ul>
   <li> Centralize o nome do Estado em negrito</li>
</ul>

### Associação entre Estados
Uma associação de sucessor de estado é visualizada por uma linha sólida com uma ponta de seta aberta conectando um estado com seu estado sucessor. A linha pode consistir em um ou mais segmentos conectados.

<p align="center">
 <img src="https://github.com/lucascampello/EGG/assets/19650956/5de05751-1d9d-4c9d-8299-0f88cd4f0bfa" width="20%" alt=""> <br/>
 <b> Figura 11: Representação visual da Linguagem para associações de estados </b>
</p>

**Style Guidelines (Diretrizes de estilo):**
<ul>
   <li> Coloque o estado inicial na parte superior do diagrama e o estado final na parte inferior do diagrama.</li>
   <li> Use sucessores de estado para visualizar uma sequência lógica por meio de estados, do início ao fim. Visualize sucessores alternativos apenas quando houver conjuntos de estados mutuamente exclusivos envolvidos na sequência do início ao fim. Dentro de uma sequência específica do início ao fim, podemos assumir que qualquer loop ou alternância é permitido sem visualizar os sucessores correspondentes.</li>
</ul>

<a href="https://github.com/lucascampello/EGG/wiki/Linguagem"> :arrow_up_small: Voltar ao Início do Tópico </a>
***

### Cards (Cartões)

Um cartão apresenta um resumo sucinto das coisas mais importantes que você precisa lembrar sobre um elemento. Em muitos casos, tudo o que um praticante precisa para ser capaz de aplicar um kernel ou uma prática é um conjunto de cartas correspondente.

Em particular, as cartas são fáceis de manifestar como entidades físicas (imprima-as no papel), o que as torna muito práticas e naturais para os praticantes colocarem na mesa, brincarem e raciocinarem sobre; tudo com o objetivo de orientar os praticantes em sua maneira de trabalhar.

<p align="center">
 <img src="https://github.com/lucascampello/EGG/assets/19650956/bdcdbd52-c29d-45c0-84a2-199c861b02b9" width="80%" alt="Estrutura de um Cartão"> <br/>
 <b> Figura 12: Estrutura de um Cartão </b>
</p>

**Style Guidelines (Diretrizes de estilo):**
<ul>
   <li>Coloque o nome do proprietário em negrito no canto superior direito do cartão e use uma fonte com tamanho menor do que para o nome do elemento no canto superior esquerdo.</li>
</ul>

<ul>
  <li><a href="https://github.com/lucascampello/EGG/wiki/Cart%C3%B5es-Alphas-(Cart%C3%B5es-Alfas)">Cartões Alfas</a></li>
  <li><a href="https://github.com/lucascampello/EGG/wiki/Cart%C3%B5es-de-Detalhes">Cartões de Detalhes</a></li>
  <ul>
      <li><a href="https://github.com/lucascampello/EGG/wiki/Cart%C3%B5es-de-Detalhes#alpha-state-detail-card-cart%C3%A3o-de-detalhe---estado-alfa">Cartão de Detalhe - Estados Alfa</a></li>
      <li><a href="https://github.com/lucascampello/EGG/wiki/Cart%C3%B5es-de-Detalhes#alpha-detail-card-cart%C3%A3o-de-detalhe---alfa">Cartão de Detalhe - Alfa</a></li>
  </ul>
</ul>

<a href="https://github.com/lucascampello/EGG/wiki/Linguagem"> :arrow_up_small: Voltar ao Início do Tópico </a>
***

### Diagrams (Diagramas)
Os diagramas são introduzidos listando os nós gráficos e links a serem incluídos nos diagramas. Cada nó e link refere-se à especificação de sintaxe de um elemento individual.

<a href="https://github.com/lucascampello/EGG/wiki/Linguagem"> :arrow_up_small: Voltar ao Início do Tópico </a>
***
