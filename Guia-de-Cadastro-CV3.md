## Informações gerais sobre a linguagem
**Nome:** CV3

**Robô associado:** Lego Mindstorms EV3

**Descrição:** Linguagem baseada em C utilizada para programação de robôs Lego MindStorms CV3.

## Compilação e envio
**Código de compilação:** 

`make`

**Extensão da linguagem:** c

**Extensão do código enviado:** 

**Chamada de sistema para envio:** 

`dll -r ProgramaCV3.rbf & dll -d cv3`


## Cabeçalho e rodapé

**Cabeçalho**

`/*`

 `* W-Educ`

 `* www.natalnet.br/w-educ`

 `* (C) Copyright 2014`

`* Programa 1 - Andar em sentido direto por 4 segundos`

 `*/`

`#include "CV3.h"`

`#define  a OUT_A`

`#define  b OUT_B`

`#define  c OUT_C`

`#define  d OUT_D`

`#define  ab OUT_AB`

`#define  ac OUT_AC`

`#define  ad OUT_AD`

`#define  ba OUT_BA`

`#define  bc OUT_BC`

`#define  bd OUT_BD`

`#define  ca OUT_CA`

`#define  cb OUT_BC`

`#define  cd OUT_CD`

`#define  da OUT_DA`

`#define  db OUT_DB`

`#define  dc OUT_DC`

`#define  abcd OUT_ALL`

`#define  abc OUT_ABC`


### Função principal e procedimentos
**Declaração da função principal:** 

`int main(){`

`OutputInit();`

`ButtonLedInit();`

`LCD tela;  `

`LcdInit(tela.Lcd);`

`LcdClear(tela.Lcd);`

`SoundInit();`

`SoundOpen();`

`comandos`

`ButtonLedExit();`

`SoundClose();`

`SoundExit();`

`LcdExit();`

`OutputClose();`

`OutputExit();`

`}`

**Declaração de outras funções:** 

`void funcao(){comandos}`

**Chama de funções:** 

`funcao();`

## Tipos de dados
**Declaração de texto:** 

`char variavel[] = "valor";`

**Declaração de número:**

`float variavel = valor;`

**Declaração de booleano:** 

`bool variavel = valor;`

**Verdadeiro:** 

`true`

**Falso:** 

`false`

## Operadores lógicos e relacionais

**e:** &&

**ou:** ||

**!:** !

**=:** ==

**!=:** !=

**>:** >

**>=:** >=

**<:** <

**<=:** <=

## Estruturas de controle de fluxo

### **Se:** 

`if (condicao) {`

  `comandos1`

`}`

`else {`

  `comandos2`

`}`

### **Enquanto:** 

`while (condicao) {`

  `comandos`

`}`

### **Repita:**

`int k;`
`for (k = 0; k < var; k++) {`

`}`

### **Teste:** 

`switch (variavel) {`

  `//teste1`

  `case (valor1): comandos1`

     break;

  `//teste2`

  `default: comandos2`

     break;

  `//fim`

`}`

### **Para:** 

`int variavel;`
`for (variavel = valor1; variavel <= valor2; variavel = passo + variavel) {`

  `comandos`

`}`


### **Farei:** 

`do {`

  `comandos`

`} while (condicao);`

### **Sair:** 

`break;`

## Funções

### **Nome:** definirtoque

**Tipo:** Outros

**Retorno:** Void

**Nº de parâmetros:** 1

**Código:** 

`SetSensorTouch(IN_var1(int));`

### **Nome:** terminartoque

**Tipo:** Outros

**Retorno:** Void

**Nº de parâmetros:** 1

**Código:** 

`CloseTouch();`

### **Nome:** terminarultra

**Tipo:** Outros

**Retorno:** Void

**Nº de parâmetros:** 1

**Código:** 

`CloseUS();`

### **Nome:** terminarcor

**Tipo:** Outros

**Retorno:** Void

**Nº de parâmetros:** 1

**Código:** 

`CloseColor();`


### **Nome:** terminarluz

**Tipo:** Outros

**Retorno:** Void

**Nº de parâmetros:** 1

**Código:** 

`CloseColor();`

### **Nome:** definircor

**Tipo:** Outros

**Retorno:** Void

**Nº de parâmetros:** 1

**Código:** 

`SetSensorColorFull(IN_var1(int));`

### **Nome:** definirluz

**Tipo:** Outros

**Retorno:** Void

**Nº de parâmetros:** 1

**Código:** 

`SetSensorColorRed(IN_var1(int));`

### **Nome:** definirultra

**Tipo:** Outros

**Retorno:** Void

**Nº de parâmetros:** 1

**Código:** 

`SetSensorUS(IN_var1(int));`

### **Nome:** ultra

**Tipo:** Leitura

**Retorno:** float

**Nº de parâmetros:** 1

**Código:** 

`SensorUS(IN_var1(int))`

### **Nome:** cor

**Tipo:** Leitura

**Retorno:** float

**Nº de parâmetros:** 1

**Código:** 

`SensorColor(IN_var1(int))`

### **Nome:** luz

**Tipo:** Leitura

**Retorno:** float

**Nº de parâmetros:** 1

**Código:** 

`SensorColor(IN_var1(int))`

### **Nome:** toque

**Tipo:** Leitura

**Retorno:** float

**Nº de parâmetros:** 1

**Código:** 

`SensorTouch(IN_var1(int))`

### **Nome:** espere

**Tipo:** Outros

**Retorno:** Void

**Nº de parâmetros:** 1

**Código:** 

`Wait(var1(int));`

### **Nome:** frente

**Tipo:** Movimentação

**Retorno:** Void

**Nº de parâmetros:** 3

**Código:** 

`OnFwd(var1(String), var2(int));`

`Wait(var3(int));`

### **Nome:** tras

**Tipo:** Movimentação

**Retorno:** Void

**Nº de parâmetros:** 3

**Código:** 

`OnRev(var1(String), var2(int));`

`Wait(var3(int));`

### **Nome:** girar

**Tipo:** Movimentação

**Retorno:** Void

**Nº de parâmetros:** 5

**Código:** 

`OnFwd(var1(String), var2(int));`

`OnRev(var3(String), var4(int));`

`Wait(var5(int));`

### **Nome:** giraresquerda

**Tipo:** Movimentação

**Retorno:** Void

**Nº de parâmetros:** 5

**Código:** 

`RotateMotorEx(var1(string), var2(int), var3(int), var4(int), true, true);`

### **Nome:** girardireita

**Tipo:** Movimentação

**Retorno:** Void

**Nº de parâmetros:** 5

**Código:** 

`RotateMotorEx(var1(string), var2(int), var3(int), -var4(int), true, true);`

### **Nome:** parar

**Tipo:** Movimentação

**Retorno:** Void

**Nº de parâmetros:** 1

**Código:** 

`Off(var1(String));`

### **Nome:** tocar

**Tipo:** Outros

**Retorno:** Void

**Nº de parâmetros:** 2

**Código:** 

`PlayTone(var1(int), var2(int));`

### **Nome:** frenterotacao

**Tipo:** Movimentação

**Retorno:** Void

**Nº de parâmetros:** 3

**Código:**

`RotateMotor(var1(String), var2(int), var3(int));`

### **Nome:** trasrotacao

**Tipo:** Movimentação

**Retorno:** Void

**Nº de parâmetros:** 3

**Código:** 

`RotateMotor(var1(String), -var2(int), var3(int));`

### **Nome:** escrever

**Tipo:** Escrita

**Retorno:** Void

**Nº de parâmetros:** 3

**Código:** 

`LcdText(tela.Lcd, var1(int), var2(int), var3(String));`


### **Nome:** escrevernumero

**Tipo:** Escrita

**Retorno:** Void

**Nº de parâmetros:** 3

**Código:**

`LcdNum(tela.Lcd, var1(int), var2(int), var3(int));`

### **Nome:** limpar

**Tipo:** Escrita

**Retorno:** Void

**Nº de parâmetros:** 0

**Código:**

`LcdClear(tela.Lcd);`

### **Nome:** alerta

**Tipo:** Escrita

**Retorno:** Void

**Nº de parâmetros:** 1

**Código:**

`SetLedWarning(true);`
`Wait(var1(int));`
`SetLedWarning(false);`