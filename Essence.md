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

## Activity Spaces (Espaços de Atividade)

O conjunto de espaços de atividades que complementam os Alfas por fornecer uma visão baseada em atividades da engenharia de software.

<p align="center">
    <img src="https://github.com/lucascampello/EGG/assets/19650956/f9db0d0d-1ab6-4d72-bdbb-1bf3b8bee4ce" alt="Activity Spaces (Espaços de Atividade)" width="70%"> <br />
    <b>Figura X: Espaços de Atividade</b>
</p>

Na área de interesse do cliente a equipe deve entender a oportunidade e envolver as partes interessadas:

* **Explore Possibilities (Explorar possibilidades)**: Explore as possibilidades apresentadas pela criação de um sistema de software novo ou aprimorado. Isso inclui a análise da oportunidade a ser abordada e a identificação das partes interessadas.

* **Understand Stakeholder Needs (Entenda as necessidades das partes interessadas)**: envolva-se com as partes interessadas para entender suas necessidades e garantir que os resultados corretos sejam produzidos. Isso inclui identificar e trabalhar com os representantes das partes interessadas para progredir na oportunidade.

* **Ensure Stakeholder Satisfaction (Garantir a satisfação das partes interessadas):** compartilhar os resultados do trabalho de desenvolvimento com as partes interessadas para obter sua aceitação do sistema produzido e verificar se a oportunidade foi abordada com sucesso

* **Use the System (Use o sistema)**: observe o uso do sistema em um ambiente ao vivo e como isso beneficia as partes interessadas.

Na área de interesse da solução a equipe deve desenvolver uma solução apropriada para explorar a oportunidade e satisfazer as partes interessadas:

* **Understand the Requirements (Compreender os Requisitos)**: Estabelecer um entendimento compartilhado do que o sistema a ser produzido deve fazer.

* **Shape the system (Modela o sistema)**: Modele o sistema de forma que seja fácil de desenvolver, mudar e manter, e que possa lidar com as demandas atuais e futuras esperadas. Isso inclui o design geral e a arquitetura do sistema a ser produzido.

* **Implement the System (Implementar o sistema)**: Construa um sistema implementando, testando e integrando um ou mais elementos do sistema. Isso inclui correção de bugs e testes de unidade.

* **Test the System (Testar o Sistema)**: Verifique se o sistema produzido atende aos requisitos das partes interessadas.

* **Deploy the System (Implantar o Sistema)**: Pegue o sistema testado e disponibilize-o para uso fora da equipe de desenvolvimento.

* **Operate the System (Operar o sistema)**: suporte ao uso do sistema de software no ambiente real.

Na área de interesse do esforço a equipe deve ser formada e desenvolver o trabalho de acordo com o modo de trabalho acordado (quem concorda depende das restrições e regras de governança da equipe):

* **Prepare to do the Work (Prepare-se para fazer o Trabalho)**: Configure a equipe e seu ambiente de trabalho. Entenda e se comprometa a concluir o trabalho.

* **Coordinate Activity (Coordenar Atividade)**: Coordenar e dirigir o trabalho da equipe. Isso inclui todo o planejamento e replanejamento contínuo do trabalho e a reformulação da equipe.

* **Support the Team (Apoie a Equipe)**: Ajude os membros da equipe a se ajudarem, colaborarem e melhorarem sua forma de trabalhar.

* **Track Progress (Acompanhe o progresso)**: Meça e avalie o progresso feito pela equipe.

* **Stop the Work (Pare o trabalho)**: Encerrar o empreendimento de engenharia de software e entregar as responsabilidades da equipe


<a href="https://github.com/lucascampello/EGG/wiki/Kernel"> :arrow_up_small: Voltar ao Início do Tópico </a>

***

## Competencies (Competências)

As competências complementam os Alfas e os espaços de atividades fornecendo uma visão dos principais recursos necessários para realizar o trabalho de engenharia de software.

<p align="center">
    <img src="https://github.com/lucascampello/EGG/assets/19650956/a069d7dc-7aa6-42a8-bdc0-5b93af15110b" alt="Competencies (Competências)" width="60%"> <br />
    <b>Figura X: Competências</b>
</p>

Na área de interesse do cliente a equipe deve ser capaz de demonstrar uma compreensão clara do negócio e aspectos técnicos de seu domínio e têm a capacidade de comunicar com precisão os pontos de vista de suas partes interessadas. Esse requer que as seguintes competências estejam disponíveis para a equipe:

* **Stakeholder Representation (Representação das Partes Interessadas)**: Esta competência encapsula a capacidade de reunir, comunicar e equilibrar as necessidades de outras partes interessadas e representar com precisão seus pontos de vista.

Na área de interesse da solução a equipe deve ser capaz de capturar e analisar os requisitos e construir e operar um sistema de software que os atenda. Isso requer que as seguintes competências estejam disponíveis para a equipe:

* **Analysis (Análise)**: Esta competência encapsula a capacidade de compreender as oportunidades e as necessidades das partes interessadas relacionadas e transformá-las em um conjunto de requisitos acordado e consistente.

* **Development (Desenvolvimento)**: Esta competência engloba a capacidade de projetar e programar sistemas de software eficazes seguindo os padrões e normas acordados pela equipe.

* **Test (Teste)**: Esta competência engloba a capacidade de testar um sistema, verificando se ele é utilizável e se atende aos requisitos.

Na área de interesse do esforço a equipe deve ser capaz de se organizar e gerenciar sua carga de trabalho. Isso requer que as seguintes competências estejam disponíveis para a equipe:

* **Leadership (Liderança)**: Esta competência permite a uma pessoa inspirar e motivar um grupo de pessoas para alcançar uma conclusão bem-sucedida de seu trabalho e atingir seus objetivos.

* **Management (Gestão)**: Esta competência engloba a capacidade de coordenar, planejar e acompanhar o trabalho realizado por uma equipe.

<a href="https://github.com/lucascampello/EGG/wiki/Kernel"> :arrow_up_small: Voltar ao Início do Tópico </a>

***

## Alpha States (Estados Alfas)

<p align="center">
    <img src="https://github.com/lucascampello/EGG/assets/19650956/7d52f54f-355c-4d25-956c-05bf824d8429" alt="Alpha States (Estados Alfa)" width="80%"> <br />
    <b>Figura X: Estados Alfas</b>
</p>

<a href="https://github.com/lucascampello/EGG/wiki/Kernel"> :arrow_up_small: Voltar ao Início do Tópico </a>

***