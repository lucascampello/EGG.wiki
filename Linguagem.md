A linguagem define não apenas elementos estáticos como Alfas e Produtos de Trabalho, mas também estados associados a eles, ela pode ser usada não apenas para expressar descrições de métodos estáticos, mas também semântica dinâmica. Usando os Estados Alfas individuais e seus Produtos de Trabalho constituintes, o estado geral de um empreendimento de engenharia de software pode ser expresso. Com base nisso, a semântica denotacional pode ser definida para uma função que apoia uma equipe na execução de um empreendimento de engenharia de software, usando o estado atual e uma especificação do estado desejado para criar uma lista de “coisas a fazer” de atividades a serem executadas. executado pela equipe.

Em um empreendimento grande ou complexo, esta função pode ser fornecida por uma ferramenta especializada. Em empreendimentos menores, onde a sobrecarga de suporte de ferramenta não pode ser justificada, a função representa uma receita manual que pode ser seguida para determinar a orientação sobre como proceder.

# Especificação Técnica

Essa especificação é construída usando uma combinação de três técnicas diferentes: um <b>metamodelo</b>, uma <b>linguagem formal</b> e uma <b>linguagem natural</b>. O <b>metamodelo</b> expressa a sintaxe abstrata e algumas restrições nas relações estruturais entre os elementos. Um invariante é fornecido para cada elemento que, juntamente com as restrições estruturais do metamodelo, fornece as regras de boa formação da linguagem (a semântica estática). As invariantes e algumas operações adicionais são declaradas usando a Object Constraint Language (OCL) como a linguagem formal usada neste documento. A <b>composição dos elementos</b>, bem como a <b>semântica dinâmica</b> são descritas usando linguagem natural (inglês) acompanhadas de definições formais usando o Vienna Development Method (Método de Desenvolvimento de Viena), quando apropriado.

Para fins práticos iremos nos deter na apresentação da linguagem com a semântica dinâmica, caso seja necessário maior detalhamento quanto a nossa apresentação neste Wiki sugerimos a leitura completa da descrição da linguagem a partir do item 9 (a partindo da página 83) da <a href="https://www.omg.org/spec/Essence/1.2/PDF">especificação do Essence 1.2</a>.

## Alphas (Alfas)
  Um Alfa é visualizado pelo seguinte símbolo, contendo o nome do Alfa ou com o nome do Alfa colocado abaixo do símbolo:
<p align="center">
 <img src="https://github.com/lucascampello/EGG/assets/19650956/72d804c9-4b8c-4272-a38a-9c6c2ab5d036" width="35%" alt=""> <br/>
 <b> Figura X : Representação visual da Linguagem para o elemento Alfa </b>
</p>

**Style Guidelines (Diretriz de Estilo):**
<ul>
  <li>Centralize o nome do Alfa em negrito, dentro do símbolo ou abaixo do símbolo.</li>
</ul>


### Associações Alfas
Uma Associação Alfa é visualizada por uma linha sólida conectando dois Alfas associados. A linha pode consistir em um ou mais segmentos conectados. A linha de associação é adornada com o nome da associação e, opcionalmente, com os limites inferior e superior dos alfas associados colocados próximo ao final da linha que conecta cada alfa.
<p align="center">
 <img src="https://github.com/lucascampello/EGG/assets/19650956/b03ba19d-4299-4161-9577-81098c3e7d6e" width="35%" alt=""> <br/>
 <b> Figura X : Representação visual da Linguagem para as associações entre Alfas </b>
</p>

**Style Guidelines (Diretriz de Estilo):**
<ul>
  <li>Centralize o nome da <b>Associação Alfa</b> acima ou abaixo da linha de associação em face simples.</li>
  <li> Uma seta aberta <b>‘>’</b> ou <b>‘<’</b> ao lado do nome da associação e apontando ao longo da linha de associação indica a ordem de leitura e compreensão da associação. Esta ponta de seta é apenas para fins de documentação e não tem significado semântico geral.</li>
  <li>Se os limites inferior e superior forem incluídos, use a notação <b>“<limite inferior>..<limite superior>”</b> como por exemplo <b>“0..3”</b>; se o limite inferior e superior forem iguais, exclua o <b>“..”</b> e mostre apenas um dos limites. Deixe um valor limite de -1 implicar um <b>“número arbitrário de instâncias”</b> e denote isso como <b>“*”</b></li>
</ul>

<a href="https://github.com/lucascampello/EGG/wiki/Linguagem"> :arrow_up_small: Voltar ao Início do Tópico </a>
***

## Kernel (Kernel)
Um Kernel é visualizado por um hexágono contendo uma roda dentada contendo o nome do Kernel ou com o nome do Kernel colocado abaixo do símbolo.

<p align="center">
 <img src="https://github.com/lucascampello/EGG/assets/19650956/6c029baa-a137-4483-a85a-d13c8cb3551e" width="30%" alt=""> <br/>
 <b> Figura X : Representação visual da Linguagem para o elemento Kernel</b>
</p>

**Style Guidelines (Diretrizes de estilo):**
<ul>
   <li>Centralize o nome do Kernel em negrito, dentro do símbolo ou abaixo do símbolo.</li>
</ul>

<a href="https://github.com/lucascampello/EGG/wiki/Linguagem"> :arrow_up_small: Voltar ao Início do Tópico </a>
***

## States (Estados)
Um Estado é visualizado por um retângulo com cantos arredondados contendo o nome do Estado.

<p align="center">
 <img src="https://github.com/lucascampello/EGG/assets/19650956/8f0d6510-1a14-4f53-808b-511b8acb463f" width="20%" alt=""> <br/>
 <b> Figura X : Representação visual da Linguagem para um estado </b>
</p>

**Style Guidelines (Diretrizes de estilo):**
<ul>
   <li> Centralize o nome do Estado em negrito</li>
</ul>

### Associação entre Estados
Uma associação de sucessor de estado é visualizada por uma linha sólida com uma ponta de seta aberta conectando um estado com seu estado sucessor. A linha pode consistir em um ou mais segmentos conectados.

<p align="center">
 <img src="https://github.com/lucascampello/EGG/assets/19650956/5de05751-1d9d-4c9d-8299-0f88cd4f0bfa" width="20%" alt=""> <br/>
 <b> Figura X : Representação visual da Linguagem para associações de estados </b>
</p>

**Style Guidelines (Diretrizes de estilo):**
<ul>
   <li> Coloque o estado inicial na parte superior do diagrama e o estado final na parte inferior do diagrama.</li>
   <li> Use sucessores de estado para visualizar uma sequência lógica por meio de estados, do início ao fim. Visualize sucessores alternativos apenas quando houver conjuntos de estados mutuamente exclusivos envolvidos na sequência do início ao fim. Dentro de uma sequência específica do início ao fim, podemos assumir que qualquer loop ou alternância é permitido sem visualizar os sucessores correspondentes.</li>
</ul>

<a href="https://github.com/lucascampello/EGG/wiki/Linguagem"> :arrow_up_small: Voltar ao Início do Tópico </a>
***

## Cards (Cartões)

Um cartão apresenta um resumo sucinto das coisas mais importantes que você precisa lembrar sobre um elemento. Em muitos casos, tudo o que um praticante precisa para ser capaz de aplicar um kernel ou uma prática é um conjunto de cartas correspondente.

Em particular, as cartas são fáceis de manifestar como entidades físicas (imprima-as no papel), o que as torna muito práticas e naturais para os praticantes colocarem na mesa, brincarem e raciocinarem sobre; tudo com o objetivo de orientar os praticantes em sua maneira de trabalhar.

<p align="center">
 <img src="https://github.com/lucascampello/EGG/assets/19650956/bdcdbd52-c29d-45c0-84a2-199c861b02b9" width="80%" alt="Estrutura de um Cartão"> <br/>
 <b> Figura X : Estrutura de um Cartão </b>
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

## Diagrams (Diagramas)
Os diagramas são introduzidos listando os nós gráficos e links a serem incluídos nos diagramas. Cada nó e link refere-se à especificação de sintaxe de um elemento individual.

<a href="https://github.com/lucascampello/EGG/wiki/Linguagem"> :arrow_up_small: Voltar ao Início do Tópico </a>
***
