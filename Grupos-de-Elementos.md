
<hr>

### Kernel:

Um kernel é um conjunto de elementos usados para formar um terreno comum para descrever um esforço de engenharia de software. Um kernel é um grupo de elementos que nomeia os conceitos básicos (ou seja, alfas, espaços de atividade e competências) para um domínio (por exemplo, Engenharia de Software).

&nbsp; &nbsp; <b>'kernel' ID ':' STRING</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b>('with rules' STRING)?</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b>('owns' '{' KernelElement* '}')?</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b>('uses' '{' KernelElementRef (',' KernelElementRef)* '}')?</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b>(AddedTags)?;</b>

Isso mapeia diretamente para o elemento de idioma com o mesmo nome. O ID cria um identificador exclusivo para esse Kernel, que é mapeado para o atributo “nome”. A primeira STRING é considerada como conteúdo para a “descrição” do atributo. A segunda STRING é considerada como conteúdo para o atributo “consistencyRule”. Se este bit opcional não for usado, a string vazia deve ser usada para o atributo “consistencyRule”. KernelElementRef é um identificador exclusivo para um elemento a ser contido neste kernel.

<b>Atributos</b>

consistencyRules: String [1]

Um conjunto de regras sobre a consistência de um Kernel específico. O formato para escrever essas regras está fora do escopo desta especificação. Recomenda-se usar texto simples ou OCL

<b>Associations</b>

 Não Há

<hr>

### Pratice:

Uma prática é uma abordagem repetível para fazer algo com um objetivo específico em mente. Uma prática descreve como lidar com um aspecto específico de um empreendimento de engenharia de software, incluindo as descrições de todos os elementos relevantes necessários para expressar a orientação de trabalho desejada necessária para atingir o objetivo da prática. Uma prática pode ser definida como uma composição de outras práticas.

&nbsp; &nbsp; <b>'practice' ID ':' STRING</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b>'with objective' STRING</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b>('with measures' STRING(',' STRING)*)?</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b>('with entry' STRING(',' STRING)*)?</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b>('with result' STRING(',' STRING)*)?</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b>('with rules' STRING)?</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b>('owns' '{' PracticeElement* '}')?</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b>('uses' '{' PracticeContentRef (',' PracticeContentRef)* '}')?</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b>(AddedTags)?;</b>


<b>Attributes</b>

consistencyRules : String [1] 
  Rules on the consistency of a particular Practice. The format for  writing these rules is out of the scope of this specification. It is 
recommended to use either plain text or OCL.
objective : String [1] The objective of this Practice, expressed as a concise and isolated 
phrase. The content of this attribute should be an explicit and short 
statement that describes the goal that the practice pursues. Additional 
explanations can be given in the attribute “description” inherited from 
“ElementGroup”.
measures : String [0..*] List of standard units used to evaluate the practice performance and 
the objectives’ achievement.
entry : String [0..*] Expected characteristics of elements needed to start the execution of a 
practice.
result: String [0..*] Expected characteristics of elements required as outputs after the 
execution a practice is completed.
