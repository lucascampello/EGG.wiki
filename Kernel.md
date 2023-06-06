# Kernel 

## Areas of Concern (Áreas de Interesses)

O Kernel é organizado em três áreas distintas de interesse, cada uma focando em um aspecto específico da engenharia de software.

Ao longo dos diagramas no corpo da especificação do kernel, as três áreas de interesse são distinguidas com códigos de cores diferentes, 
onde verde representa o cliente, amarelo a solução e azul o esforço. As cores facilitarão a compreensão e rastreamento de qual área de 
interesse possui quais Alfas e Espaços de Atividade. Também adicionamos rótulos textuais para que o leitor não precise confiar totalmente nos códigos de 
cores.

<p align="center">
    <img src="https://github.com/lucascampello/EGG/assets/19650956/2854695e-f423-41d3-a001-66c8d606a1e0" alt="Áreas de Interesses" width="45%"> <br />
    <b>Figura 1: Áreas de Interesse</b>
</p>

**Customer (Clientes)**: Esta área de interesse representa tudo o que tem a ver com o uso e exploração reais do sistema de software a ser produzido.

**Solution (Soluções)**: Esta área de interesse compreende tudo necessário para realizar a especificação e desenvolvimento do sistema de software.

**Endeavor (Esforços)**: Esta área de preocupação representa tudo relativo a equipe e a maneira como eles realizam seu trabalho.

<a href="https://github.com/lucascampello/EGG/wiki/Kernel"> :arrow_up_small: Voltar ao Início do Tópico </a>
***


## Alphas (Alfas)
 Por definição o papel dos Alfas são: 

1. Capturar os principais conceitos envolvidos na engenharia de software;
2. Permitir que o progresso e a integridade de qualquer empreendimento de engenharia de software seja rastreados e avaliados;
3. Fornecer o terreno comum para a definição de métodos e práticas de engenharia de software;

Os Alphas não devem ser vistos como uma partição física de seu empreendimento ou apenas como produtos de trabalho abstratos. Em vez disso, representam indicadores críticos das coisas que são mais importantes para monitorar e progredir. Por exemplo, os membros da equipe, embora façam parte do Alfa Team, também são Stakeholders e, portanto, também podem fazer parte do Alfa Stakeholders. 

Observe que os Alfas são agnósticos em relação às suas práticas e métodos escolhidos. 

Cada um dos Alphas tem um pequeno conjunto de estados predefinidos que são usados ao avaliar o progresso e a saúde do projeto. 
Cada um dos Alphas tem um pequeno conjunto de estados predefinidos que são usados ao avaliar o progresso e a saúde do projeto. 
<p align="center">
    <img src="https://github.com/lucascampello/EGG/assets/19650956/9986cfc1-ed1f-45e4-9b26-d6abcf8c8cdf" alt="Alphas (Alfas)" width="80%"> <br />
    <b>Figura 2: Alfas</b>
</p>

**Stakeholder (Parte Interessada):** São as pessoas, grupos ou organizações que afetam ou são afetados por um sistema de software.

Associação das Partes Interessadas:

* _provide > Opportunity_ (Fornecer > Oportunidade) - As partes interessadas fornecem oportunidade.

* _support > Team_ (Suporte > Equipe) - Equipe de suporte às partes interessadas.

* _demand > Requirements_ (Demanda > Requisitos) - Os Stakeholders exigem Requisitos.

* _use and consume > Software System_ (Usa e Consome > O Sistema) - As partes interessadas usam e consomem o sistema de software.


**Opportunity (Oportunidade):** Conjunto de circunstâncias que torna apropriado o desenvolvimento ou alteração de um sistema de software.

Associação da Oportunidade:

* _focuses > Requirements_ (Focos > Requisitos) - Oportunidade enfoca Requisitos.

**Requirements (Requisitos):** O que o sistema de software deve fazer para abordar a oportunidade e satisfazer os stakeholders.

Associação dos Requisitos:

* _scopes and constrains > Work_ (escopos e restrições > Trabalho) - O escopo dos Requisitos e restringe o Trabalho.

**Software System (Sistema de Software):** Um sistema composto de software, hardware e dados que fornece seu valor principal pela execução do software.

Associação do Sistema de Software:

* _helps to address > Opportunity_ (ajuda a abordar > Oportunidade) - O sistema de software ajuda a abordar a oportunidade.

* _fulfills > Requirements_ (preenche > Requisitos) - Os Sistemas de Software atendem aos Requisitos.

**Team (Equipe):** Grupo de pessoas responsáveis pelo desenvolvimento, manutenção, entrega ou suporte de um sistema de software.
Associação da Equipe:

* _produces > Software System_ (produz > Sistema de Software) - Equipe produz sistema de software.

* _performs and plans > Work_ (executa e planeja > Trabalho) - A equipe executa e planeja o trabalho.

* _applies > Way-of-Working_ (aplica > Método de Trabalho) - A equipe aplica o método de trabalho.
 
**Work (Trabalho):** Atividades que envolvem esforço mental ou físico realizados para atingir um resultado.
Associação do Trabalho:

* _updates and changes > Software System_ (Atualiza e Muda > Sistema de Software) - Atualizações de trabalho e alterações no sistema de software.

* _set up to address > Opportunity_ (Organiza > Oportunidade) - Trabalha para organizar a abordagem da oportunidade.


**Way of Working (Método de Trabalho)**: O conjunto personalizado de práticas e ferramentas usadas por uma equipe para orientar e apoiar seu trabalho.

Associação do Método de Trabalho:

* _guides > Work_ (Guia > Trabalho) - Método de Trabalho orienta o trabalho.

<a href="https://github.com/lucascampello/EGG/wiki/Kernel"> :arrow_up_small: Voltar ao Início do Tópico </a>
***

## Alpha States (Estados Alfas)

Os estados alfas são divididos em dois cartões, um contendo os estados e outros cartões com uma lista de verificação para determinar cada uma das situações necessárias para definir a conclusão ou não daquele estado.

Estas listas de verificação predefinidas não servem apenas como um comportamento de progressão lineares unidirecionais. Sendo assim, cada estado alta permite reavaliar a condição do Alfa em um determinado momento, não atendendo a todos os itens da lista de verificação, o Alfa poderá voltar a um estado anterior.  Você também pode iterar pelos estados várias vezes, dependendo de sua escolha de práticas. 

<p align="center">
    <img src="https://github.com/lucascampello/EGG/assets/19650956/7d52f54f-355c-4d25-956c-05bf824d8429" alt="Alpha States (Estados Alfa)" width="80%"> <br />
    <b>Figura 3: Estados Alfas</b>
</p>
<ul>
  <li><a href="https://github.com/lucascampello/EGG/wiki/Estado-Alfa:-Stakeholders-(Parte-Interessada)"> Estado Alfa - Partes Interessadas</a></li>
  <li><a href="https://github.com/lucascampello/EGG/wiki/Estado-Alfa:-Opportunity-(Oportunidades)"> Estado Alfa - Oportunidade</a></li>
  <li><a href="https://github.com/lucascampello/EGG/wiki/Estado-Alfa:-Requirements-(Requisitos)"> Estado Alfa - Requisitos</a></li>
  <li><a href="https://github.com/lucascampello/EGG/wiki/Estado-Alfa:-System-Software-(Sistema-de-Software)"> Estado Alfa - Sistema de Software</a></li>
  <li><a href="https://github.com/lucascampello/EGG/wiki/Estado-Alfa:-Team-(Equipe)"> Estado Alfa - Equipe</a></li>
  <li><a href="https://github.com/lucascampello/EGG/wiki/Estado-Alfa:-Work-(Trabalho)"> Estado Alfa - Trabalho</a></li>
  <li><a href="https://github.com/lucascampello/EGG/wiki/Estado-Alfa:-Way-of-Work-(M%C3%A9todo-de-Trabalho)"> Estado Alfa - Método de Trabalho</a></li>
</ul>

<a href="https://github.com/lucascampello/EGG/wiki/Kernel"> :arrow_up_small: Voltar ao Início do Tópico </a>
***

## Activity Spaces (Espaços de Atividade)

O conjunto de espaços de atividades complementam os Alphas ao fornecer uma visão baseada em atividades da engenharia de software. 

<p align="center">
    <img src="https://github.com/lucascampello/EGG/assets/19650956/f9db0d0d-1ab6-4d72-bdbb-1bf3b8bee4ce" alt="Activity Spaces (Espaços de Atividade)" width="70%"> <br />
    <b>Figura 4: Espaços de Atividade</b>
</p>
Na área de interesse do cliente a equipe deve entender a oportunidade e envolver as partes interessadas:
 
* **Explore Possibilities** (Explorar possibilidades): Explorar as possibilidades apresentadas pela criação de um sistema de software novo ou aprimorado. 

* **Understand Stakeholder Needs** (Entenda as necessidades das partes interessadas): Envolva-se com as partes interessadas para entender suas necessidades e garantir que os resultados corretos sejam produzidos. Isso inclui identificar e trabalhar com os representantes das partes interessadas para progredir na oportunidade.

* **Ensure Stakeholder Satisfaction** (Garantir a satisfação das partes interessadas): compartilhar os resultados do trabalho de desenvolvimento com as partes interessadas para 
obter a aceitação do sistema produzido e verificar se a oportunidade foi abordada com sucesso.

* **Use the System** (Use o Sistema): Observe o uso do sistema em um ambiente vivo e como isso beneficia as partes interessadas.

Na área de interesse da solução a equipe deve desenvolver uma solução apropriada para explorar a oportunidade e satisfazer as partes interessadas:

* **Understand the Requirements** (Compreender os Requisitos): Estabelecer um entendimento compartilhado do que o sistema a ser produzido deve fazer.

* **Shape the System** (Modelar o sistema): Molde o sistema de forma que seja fácil de desenvolver, mudar e manter, e que possa lidar com as demandas atuais e futuras esperadas. Isso inclui o design geral e a arquitetura do sistema a ser produzido.

* **Implement the System** (Implementar o sistema): Construa um sistema implementando, testando e integrando um ou mais elementos do sistema.  Isso inclui correção de bugs e testes de unidade.

* **Test the System** (Testar o sistema): Verificar se o sistema produzido atende aos requisitos dos stakeholders

* **Deploy the System** (Implantar o sistema): Pegue o sistema testado e disponibilize-o para uso fora da equipe de desenvolvimento.

* **Operate the System** (Operar o sistema): Suporta o uso do sistema de software no ambiente ao vivo.

Na área de interesse do esforço a equipe deve ser formada e desenvolver o trabalho de acordo com o modo de trabalho acordado (quem concorda depende das restrições e regras de governança da equipe):

* **Prepare to do the Work** (Preparar para fazer o Trabalho): Configure a equipe e seu ambiente de trabalho. Entenda e comprometa-se a concluir o trabalho.

* **Coordinate Activity** (Coordenar atividade): Coordenar e dirigir o trabalho da equipe. Isso inclui todo o planejamento e replanejamento em andamento do trabalho e reformulação da equipe.

* **Support the Team** (Apoiar a equipe): Ajude os membros da equipe a se ajudarem, colaborarem e melhorarem sua forma de trabalhar.

* **Track Progress** (Acompanhar o progresso): meça e avalie o progresso feito pela equipe.

* **Stop the Work** (Parar o trabalho): Encerrar o empreendimento de engenharia de software e entregar as responsabilidades da equipe.


<a href="https://github.com/lucascampello/EGG/wiki/Kernel"> :arrow_up_small: Voltar ao Início do Tópico </a>
***

## Competencies (Competências)

O conjunto de competências complementam os Alfas e os Espaços de Atividades para fornecer uma visão dos principais recursos necessários para realizar o trabalho de engenharia de software. 

<p align="center">
    <img src="https://github.com/lucascampello/EGG/assets/19650956/a069d7dc-7aa6-42a8-bdc0-5b93af15110b" alt="Competencies (Competências)" width="60%"> <br />
    <b>Figura 5: Competências</b>
</p>

Na área de interesse cliente a equipe deve ser capaz de demonstrar uma compreensão clara dos aspectos comerciais e técnicos de seu domínio e ter a capacidade de comunicar com precisão as opiniões de seus stakeholders. Isso requer que as seguintes competências estejam disponíveis para a equipe:

* **Stakeholder Representation** (Representação das partes interessadas): Esta competência encapsula a capacidade de reunir, comunicar e equilibrar as necessidades de outras partes interessadas e representam com precisão seus pontos de vista.

Na área de interesse solução a equipe deve ser capaz de capturar e analisar os requisitos e construir e operar um sistema de software que os atenda. Isso requer que as seguintes competências estejam disponíveis para a equipe:

* **Analysis** (Análise): Esta competência engloba a capacidade de entender as oportunidades e suas partes interessadas relacionadas necessidades e transformá-las em um conjunto de requisitos acordado e consistente.

* **Development** (Desenvolvimento): Esta competência engloba a capacidade de projetar e programar sistemas de software eficazes seguindo os padrões e normas acordados pela equipe.

* **Testing** (Teste): Esta competência engloba a capacidade de testar um sistema, verificando se ele é utilizável e se atende aos requisitos.


Na área de interesse do esforço a equipe deve ser capaz de se organizar e gerenciar sua carga de trabalho. Isso requer que as seguintes competências estejam disponíveis para a equipe:

* **Leadership** (Liderança): Esta competência permite a uma pessoa inspirar e motivar um grupo de pessoas para alcançar uma conclusão bem-sucedida de seu trabalho e atingir seus objetivos.

* **Management** (Gerenciamento): Esta competência engloba a capacidade de coordenar, planejar e acompanhar o trabalho realizado por uma equipe.


Cada competência tem cinco níveis de realização padrão em todas as competências essenciais:
<table>
  <tr>
    <td> Nível da Competência </td>
    <td> Descrição </td>
  </tr>
  <tr>
    <td> 1- Assists (Assistente) </td>
    <td> 
        Demonstra uma compreensão básica dos conceitos envolvidos e pode seguir instruções. <br />
        A seguir, descrevem-se as características de um indivíduo de Nível 1:
         <ul>  
             <li> Compreende e conduz a si mesmo de maneira profissional. </li>
             <li> É capaz de responder corretamente a perguntas básicas dentro de seu domínio.</li>
             <li> É capaz de realizar a maioria das funções básicas dentro do domínio. </li>
             <li> Consegue seguir instruções e realizar tarefas básicas. </li>
         </ul>
    </td>
  </tr>
  <tr>
    <td> 2- Applies (Executor) </td>
    <td> 
        Capaz de aplicar os conceitos em contextos simples, aplicando rotineiramente a experiência adquirida até o momento.<br />
        A seguir, descrevem-se as características de um indivíduo de Nível 2:
         <ul>  
             <li>É capaz de colaborar com outras pessoas dentro da equipe.</li>
             <li>É capaz de atender às demandas de rotina e executar requisitos de trabalho simples.</li>
             <li>Consegue lidar com desafios simples com confiança.</li>
             <li>Consegue lidar com requisitos de trabalho simples, mas precisa de ajuda para lidar com quaisquer complicações ou dificuldades.</li>
             <li>É capaz de raciocinar sobre o contexto e tirar conclusões sensatas.</li>
         </ul>
    </td>
  </tr>
  <tr>
    <td> 3- Masters (Mestre) </td>
    <td> 
        Capaz de aplicar os conceitos na maioria dos contextos e tem experiência para trabalhar sem supervisão.<br />
        A seguir, descrevem-se as características de um indivíduo de Nível 3:
         <ul>  
             <li> É capaz de satisfazer a maioria das demandas e requisitos de trabalho.</li>
             <li>É capaz de falar o idioma do domínio da competência com facilidade e precisão.</li>
             <li>É capaz de se comunicar e explicar seu trabalho.</li>
             <li>É capaz de dar e receber feedback construtivo.</li>
             <li>Conhece os limites de sua capacidade e quando recorrer a conselhos de especialistas.</li>
             <li>Trabalha em nível profissional com pouca ou nenhuma orientação.</li>
         </ul>
    </td>
  </tr>
  <tr>
    <td> 4- Adapts (Adaptado) </td>
    <td>Capaz de julgar quando e como aplicar os conceitos a contextos mais complexos. Pode possibilitar que outros apliquem os conceitos. <br />
        A seguir, descrevem-se as características de um indivíduo de Nível 4:
         <ul>  
             <li>É capaz de satisfazer demandas e requisitos de trabalho complexos.</li>
             <li>É capaz de se comunicar com outras pessoas que trabalham fora do domínio.</li>
             <li>Pode orientar e ajudar outras pessoas que trabalham no domínio.</li>
             <li>É capaz de adaptar sua maneira de trabalhar para trabalhar bem com os outros, dentro e fora de seu domínio.</li>
         </ul>
    </td>
  </tr>
  <tr>
    <td> 5- Innovates (Inovado) </td>
    <td> Um especialista reconhecido, capaz de estender os conceitos a novos contextos e inspirar outros.<br />
        A seguir, descrevem-se as características de um indivíduo de Nível 5:
         <ul>  
             <li>Tem muitos anos de experiência e está atualizado sobre o que está acontecendo no domínio.</li>
             <li>É reconhecido como um especialista por seus pares.</li>
             <li>Apoia os outros no trabalho em problemas complexos.</li>
             <li>Sabe quando inovar ou fazer algo diferente e quando seguir o procedimento normal.</li>
             <li>Desenvolve soluções inovadoras e eficazes para os desafios atuais no domínio.</li>
         </ul>
    </td>
  </tr>
</table>
 


<a href="https://github.com/lucascampello/EGG/wiki/Kernel"> :arrow_up_small: Voltar ao Início do Tópico </a>

***