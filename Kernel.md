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

**Opportunity (Oportunidade):** Conjunto de circunstâncias que torna apropriado o desenvolvimento ou alteração de um sistema de software.

**Requirements (Requisitos):** O que o sistema de software deve fazer para abordar a oportunidade e satisfazer os stakeholders.

**Software System (Sistema de Software):** Um sistema composto de software, hardware e dados que fornece seu valor principal pela execução do software.

**Work (Trabalho):** Atividades que envolvem esforço mental ou físico realizados para atingir um resultado.

**Team (Equipe):** Grupo de pessoas responsáveis pelo desenvolvimento, manutenção, entrega ou suporte de um sistema de software.

<a href="https://github.com/lucascampello/EGG/wiki/Kernel"> :arrow_up_small: Voltar ao Início do Tópico </a>
***

## Alpha States (Estados Alfas)

Os estados alfas são divididos em dois cartões, um contendo os estados e outros cartões com uma lista de verificação para determinar cada uma das situações necessárias para definir a conclusão ou não daquele estado.

Estas listas de verificação predefinidas não servem apenas como um comportamento de progressão lineares unidirecionais. Sendo assim, cada estado alta permite reavaliar a condição do Alfa em um determinado momento, não atendendo a todos os itens da lista de verificação, o Alfa poderá voltar a um estado anterior.  Você também pode iterar pelos estados várias vezes, dependendo de sua escolha de práticas. 

<p align="center">
    <img src="https://github.com/lucascampello/EGG/assets/19650956/7d52f54f-355c-4d25-956c-05bf824d8429" alt="Alpha States (Estados Alfa)" width="80%"> <br />
    <b>Figura X: Estados Alfas</b>
</p>

<a href="https://github.com/lucascampello/EGG/wiki/Kernel"> :arrow_up_small: Voltar ao Início do Tópico </a>
***

## Activity Spaces (Espaços de Atividade)

O conjunto de espaços de atividades complementam os Alphas ao fornecer uma visão baseada em atividades da engenharia de software. 

<p align="center">
    <img src="https://github.com/lucascampello/EGG/assets/19650956/f9db0d0d-1ab6-4d72-bdbb-1bf3b8bee4ce" alt="Activity Spaces (Espaços de Atividade)" width="70%"> <br />
    <b>Figura X: Espaços de Atividade</b>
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


<p align="center">
    <img src="https://github.com/lucascampello/EGG/assets/19650956/a069d7dc-7aa6-42a8-bdc0-5b93af15110b" alt="Competencies (Competências)" width="60%"> <br />
    <b>Figura X: Competências</b>
</p>

<a href="https://github.com/lucascampello/EGG/wiki/Kernel"> :arrow_up_small: Voltar ao Início do Tópico </a>

***