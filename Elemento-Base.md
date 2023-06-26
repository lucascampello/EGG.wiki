O elemento base que representa o arquivo que contém a especificação é definido como:

<b>Model:</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b>elements+=GroupElement*;</b>

Um arquivo vazio é uma elemento base válido. Se não estiver vazio, o arquivo pode conter um número arbitrário de elementos.

Existem várias categorias de elementos, não necessariamente excluindo uns aos outros:

<b>GroupElement:</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b>Kernel | Practice | Library | PracticeAsset | Method;</b>


<b>PatternElement:</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b> Alpha | AlphaAssociation | AlphaContainment | WorkProduct | WorkProductManifest | Activity | ActivitySpace | ActivityAssociation | Competency | Pattern;</b>


<b>PracticeElement:</b>

&nbsp; &nbsp; &nbsp; &nbsp;  <b> PatternElement | ExtensionElement | MergeResolution | UserDefinedType;</b>


<b>AnyElement:</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b> GroupElement | PracticeElement | State | Level | CheckListItem | CompetencyLevel | PatternAssociation | Tag | Resource;</b>

<b>KernelElement:</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b> Alpha | AlphaAssociation | AlphaContainment | ActivitySpace | Competency | Kernel | ExtensionElement | MergeResolution | UserDefinedType;</b>

<b>StateOrLevel:</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b> State | Level;</b>

<b>AlphaOrWorkProduct:</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b> Alpha | WorkProduct;</b>

<b>AbstractActivity:</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b> Activity | ActivitySpace;</b>

<b>PracticeContent:</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b> PracticeElement | Practice | PracticeAsset;</b>

<b>MethodContent:</b>

&nbsp; &nbsp; &nbsp; &nbsp; <b> Practice | ExtensionElement | MergeResolution;</b>


<a href="Linguagem#regras"> :arrow_up_small: Regras </a>

<a href="Grupos-Elementos"> ➡️ Grupos de Elementos </a>