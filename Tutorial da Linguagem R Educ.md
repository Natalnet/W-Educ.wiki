## R-Educ

A linguagem R-Educ é uma linguagem de programação que foi criada para a programação de robôs. Ela reúne as estruturas básicas e tipos de dados das principais linguagens de programação e ao ser associada a ferramenta W-Educ ela se torna expansível. 
Neste tutorial apresentaremos as principais estruturas desta linguagem.

### Tarefas

**Tarefa Principal**

Todo programa escrito em linguagem R-Educ é estruturado em forma de tarefas e cada programa deve conter uma tarefa chamada de principal, nela serão inseridos os comandos a serem realizados.

`tarefa principal{`

     comandos

`}`

**Tarefas Auxiliares**

O programa pode conter outras tarefas, para tal, estas devem ser declaradas no início do programa antes da tarefa principal. A declaração de uma tarefa com nome "funcao" por exemplo, é feita como segue:

`tarefa funcao{`

     comandos

`}`

Ao declarar uma tarefa a sequência de comandos contida nela não será executada. Para que a execução de seus comandos seja realizada é necessário que o seu nome seja chamado. Para que a sequência de comandos inserida na tarefa função seja executada, por exemplo, é necessário que seja digitado o seguinte comando:

`funcao`


### Tipos de dados

A linguagem R-Educ opera sobre três tipos de dados: **texto**, **numero** e **booleano**.

**Texto**

O tipo de dado **texto** manipula variáveis do tipo string, que são sequências de símbolos e caracteres separados ou não por espaços e delimitados por aspas. Abaixo temos um exemplo da criação de uma variável do tipo texto com nome variavel e conteúdo "valor".

`texto variavel = valor`

Para alterar o conteúdo da variável texto para "novo valor" o seguinte comando deverá ser efetuado:

`variavel = "novo valor"`


**Numero**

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

`e - e lógico`

`ou - ou lógico`

`! - não lógico`

`= - igual`

`!= - diferente`

`> - maior que`

`< - menor que`

`>= - maior ou igual que`

`<= - menor ou igual que`

### Controladores de fluxo

A linguagem R-Educ possui as seguintes estruturas controladoras de fluxo: **se**, **enquanto**, **repita**, **teste**, **farei**, **para** e **sair**.

