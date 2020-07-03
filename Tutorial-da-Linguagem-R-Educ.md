## R-Educ

A linguagem R-Educ foi criada para a programação de robôs. Ela reúne as estruturas básicas e tipos de dados das principais linguagens de programação e ao ser associada a ferramenta W-Educ ela se torna expansível. 

Neste tutorial apresentaremos as principais estruturas desta linguagem.

### Inicialização

Todo programa na linguagem R-Educ deve conter as palavras reservadas **inicio** e **fim** que indicam que sequência de comandos deve ser executada ao iniciar o programa. Os programas na linguagem R-Educ devem conter obrigatoriamente a seguinte estrutura:

```
inicio
    comandos
fim
```

### Tipos de dados

A linguagem R-Educ opera sobre três tipos de dados: **texto**, **numero** e **booleano**. As variáveis de cada um destes tipos devem ser definidas antes do início do programa. Elas podem ter seus valores alterados dentro das tarefas ou no bloco de comandos após o início e antes do fim. 

**Texto**

O tipo de dado **texto** manipula variáveis do tipo String, que são sequências de símbolos e caracteres separados ou não por espaços e delimitados por aspas. Abaixo temos um exemplo da criação de uma variável do tipo texto com nome variavel e conteúdo "valor".

`texto variavel = "valor"`

Para alterar o conteúdo da variável texto para "novo valor" o seguinte comando deverá ser efetuado:

`variavel = "novo valor"`



**Número**

O tipo de dado **numero** manipula variáveis do tipo float, números que podem assumir valores inteiros ou em ponto flutuante. Abaixo temos um exemplo da criação de uma variável do tipo numero com nome variavel e conteúdo 3.

`numero variavel = 3`

Para alterar o conteúdo da variável numero para 5 o seguinte comando deverá ser efetuado:

`variavel = 5`

**Booleano**

O tipo de dado **booleano** manipula variáveis lógicas do tipo verdadeiro ou falso. Abaixo temos um exemplo da criação de uma variável do tipo booleano com nome variavel e conteúdo verdadeiro.

`booleano variavel = verdadeiro`

Para alterar o conteúdo da variável booleano para falso o seguinte comando deverá ser efetuado:

`variavel = falso`

### Operadores Lógicos e Relacionais

A linguagem R-Educ possui os seguintes operadores lógicos e relacionais:

`e` - e lógico

`ou` - ou lógico

`!` - não lógico

`==` - igual

`!=` - diferente

`>` - maior que

`<` - menor que

`>=` - maior ou igual que

`<=` - menor ou igual que

### Controladores de fluxo

A linguagem R-Educ possui as seguintes estruturas controladoras de fluxo: **se**, **enquanto**, **farei**, **repita**, **teste**, **para** e **sair**. A seguir apresentaremos como deve ser escrita cada uma dessas estruturas.

**Se**

A estrutura se da linguagem R-Educ representa o comando de seleção se-então e se-senão-então presente em todas as linguagens de programação. Esta estrutura ao ser utilizada permite selecionar quais os comandos que serão executados caso uma determinada condição seja satisfeita.

```
se (condicao) entao{
    comandos
} senao {
    outros comandos
}
```

**Enquanto**

A estrutura enquanto da linguagem R-Educ representa um comando de repetição condicional. A ideia básica é fazer com que a execução de uma série de comandos seja repetida enquanto uma determinada condição for satisfeita. Quando a condição não for mais satisfeita a repetição é finalizada.

```
enquanto (condicao) farei {
    comandos
}
```

**Farei**

A estrutura farei da linguagem R-Educ representa um comando de repetição condicional assim como o enquanto apresentado anteriormente. A única diferença entre esta estrutura e a anterior é que nesta primeiro sequência de comandos é realizada e, em seguida, a condição é avaliada, caso a condição seja satisfeita os comandos são novamente executados.

```
farei {
    comandos
} enquanto (condicao)
```

**Repita**

A estrutura repita da linguagem R-Educ representa um comando de repetição contada. A utilização desta estrutura faz com que um conjunto de comandos seja executado determinado número de vezes. Abaixo apresentamos como deve ser utilizada esta estrutura para que um conjunto de comando seja executado 5 vezes. 

```
repita 5 vezes {
    comandos
}
```

**Teste**

A estrutura teste da linguagem R-Educ representa um comando de seleção. A utilização desta estrutura faz com que o valor de uma variável do tipo texto fornecida seja avaliado e dependendo de seu valor uma determinada sequência de comandos é realizada. No código abaixo a variável testada foi chamada de variavel e caso o seu valor seja igual a valor1 a sequência de comandos denominada no código como comandos1 será executada, caso seu valor seja igual a valor2 o conjunto comandos2 será executado. Caso seu valor não seja nenhum dos apresentados a sequência de comandos denominada de comandos3 será executada.

```
teste ( variavel ) {
    caso valor1: comandos1
    caso valor2: comandos2
    outros: comandos3
}
```

**Para**

A estrutura para da linguagem R-Educ representa um comando de repetição contada. A utilização desta estrutura faz com que um conjunto de comandos seja executado determinado número de vezes. A quantidade de vezes que a sequência de comandos é realizada vai depender do valor da variável de controle que vai assumir valores desde um limite superior até um limite inferior, percorrendo-os de acordo com um determinado passo informado na estrutura. No código abaixo a variável de controle foi chamada de variavel, o limite inferior e superior de valor1 e valor2 respectivamente e o passo de x.

```
para variavel de valor1 ate valor2 passo x farei {
    comandos
}
```

Para utilizar essa estrutura é necessário definir a variável utilizada previamente.

### Tarefas

Um programa escrito em R-Educ pode conter tarefas, conjunto de comandos nomeados que também são chamados de funções, procedimentos ou sub-rotinas. Para que esta estrutura seja utilizada elas devem ser declaradas antes do início do programa. A declaração de uma tarefa com nome "funcao" por exemplo, é feita como segue:

```
tarefa funcao{
    comandos
}
```

Ao declarar uma tarefa a sequência de comandos contida nela não será executada. Para que a execução de seus comandos seja realizada é necessário que o seu nome seja chamado. Para que a sequência de comandos inserida na tarefa função seja executada, por exemplo, é necessário que seja digitado o seguinte comando:

`funcao()`

### Funções

A linguagem R-Educ é uma linguagem dinâmica. Dessa forma inúmeras funções podem ser cadastradas, estas podem requisitar ou não parâmetros, possuir ou não retornos. O cadastro de funções permite que operações específicas do dispositivo robótico em uso seja efetuada e outras estruturas presentes em outras linguagens de programação sejam realizadas. As funções cadastradas e suas formas de operação podem ser visualizadas diretamente no ambiente de programação.