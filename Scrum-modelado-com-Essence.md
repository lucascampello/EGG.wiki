## Visão geral

Ilustramos a seguir a abordagem Essence modelando a prática de gerenciamento de projetos Scrum. A prática do Scrum conforme documentada aqui é apenas para fins ilustrativos e explora como a prática do Scrum pode ser mapeada para o Kernel e Linguagem Essence. Não deve ser interpretado como um exemplo definitivo de como o Scrum deve ser representado.

Os seguintes conceitos do Scrum foram identificados no <a href="http://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-US.pdf" target="_new">Guia Scrum</a>:

<ul>
  <li> Time Scrum (roles)</li>
  <ul> 
      <li>Product Owner (P.O.)</li>
      <li>Time de Desenvolvimentos</li>
      <li>Scrum Master</li>
  </ul>
  <li> Eventos Scrum </li>
  <ul> 
      <li>O Sprint</li>
      <li>Reunião de Planejamento do Sprint</li>
      <li>Daily Scrum</li>
      <li>Revisão da Sprint</li>
      <li>Retrospectiva da Sprint</li>

  </ul>
  <li> Artefatos Scrum </li>
  <ul>
      <li><font color="#444400">Backlog do Produto</font></li>
      <li><font color="#9900FF">Backlog do Sprint</font></li>
      <li><font color="#9900FF">Incremento</font></li>
  </ul>
</ul>

<hr> 

## A Prática

### Sintaxe Gráfica

<p align="center">
 <img src="https://github.com/lucascampello/EGG/assets/19650956/e322d0bc-fd48-40f2-a121-402879522d06" width="50%" alt="Prática Scrum e seus Alfas associados"> <br/>
 <b> Figura X: Prática Scrum e seus Alfas associados</b>
</p>


### Sintaxe Textual

> ELEMENTOS DO KERNEL INSTANCIADOS
<p>
<b>kernel ESSENCE_kernel:</b><br/>
<b>&nbsp; &nbsp; &nbsp; "..."</b><br />
<b>owns {</b><br/>
<b>&nbsp; &nbsp; &nbsp; alpha Work:</b><br/>
<b>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; "...."</b><br/>
<b>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; with states {</b><br />
<b>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; state someState { </b> <br/>
<b>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; "..." </b> <br/>
<b>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; }</b> <br/>
<b>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; } </b><br />
<b>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; alpha Team:</b><br />
<b>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; "..."</b><br />
<b>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; with states { </b><br/>
<b>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; state someLevel { </b> <br/>
<b>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; "..." </b> <br/>
<b>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; }</b> <br/>
<b>&nbsp; &nbsp; &nbsp; } </b><br />
<b>} </b><br />
</p>

> INÍCIO DA MODELAGEM DA PRÁTICA SCRUM
<p>
<b>practice Scrum:</b><br/>
<b>&nbsp; &nbsp; &nbsp; "..."</b><br />
<b>&nbsp; &nbsp; &nbsp; with objective "..." </b><br/>
<b>owns {</b><br/>
<b>&nbsp; &nbsp; &nbsp; ESSENCE_kernel.Work contains 1..N Sprint</b><br />
<b>&nbsp; &nbsp; &nbsp; alpha </b>Sprint:<br />
<b>&nbsp; &nbsp; &nbsp; ESSENCE_kernel.Team contains 1 ScrumTeam</b><br />
<b>&nbsp; &nbsp; &nbsp; alpha </b>ScrumTeam:<br />
<b>&nbsp; &nbsp; &nbsp; workProduct</b> Backlog do Produto:</b><br />
<b>&nbsp; &nbsp; &nbsp; workProduct</b> Backlog da Sprint:</b><br />
<b>&nbsp; &nbsp; &nbsp; workProduct</b> Incremento:</b><br />
<b>&nbsp; &nbsp; &nbsp; type Role: "..."</b><br />
<b>&nbsp; &nbsp; &nbsp; pattern < Role ></b> Product Owner:<br />
<b>&nbsp; &nbsp; &nbsp; pattern < Role ></b> Time de Desenvolvimento:<br />
<b>&nbsp; &nbsp; &nbsp; pattern < Role ></b> Scrum Master:<br />
<b>}</b> <br/>
</p>
