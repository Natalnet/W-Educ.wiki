## Informações gerais sobre a linguagem
**Nome:** NXC

**Robô associado:** Lego Mindstorms NXT

**Descrição:** Linguagem baseada em C utilizada para programação de robôs Lego MindStorms NXT.

## Compilação e envio
**Código de compilação:** 

`diretorio/nbc diretorio/nomedoprograma.nxc -O=diretorio/nomedoprograma.rxe`

**Extensão da linguagem:** nxc

**Extensão do código enviado:** nxc

**Chamada de sistema para envio:** 

`diretorio/nbc.exe -d diretorio/nomedoprograma.nxc`


## Cabeçalho e rodapé
Para um cadastro básico desta linguagem essas informações não são necessárias.

### Função principal e procedimentos
**Declaração da função principal:** 

`task main(){comandos}`

**Declaração de outras funções:** 

`task funcao(){comandos}`

**Chama de funções:** 

`funcao();`

## Tipos de dados
**Declaração de texto:** 

`string variavel = "valor";`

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

`repeat(var){`

  `comandos`

`}`

### **Teste:** 

`switch (variavel) {`

  `//teste1`

  `case (valor1): comandos1`

     `break;`

  `//teste2`

  `default: comandos2`

     `break;`

  `//fim`

`}`

### **Para:** 

`for (int variavel = valor1; variavel < valor2; variavel+=passo) {`

  `comandos`

`}`


### **Farei:** 

`do {`

  `comandos`

`} while (condicao)`

### **Sair:** 

`break;`

## Funções

### **Nome:** definirtoque

**Tipo:** Outros

**Retorno:** Void

**Nº de parâmetros:** 1

**Código:** 

`SetSensorTouch(IN_var1(int));`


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

`SetSensorLowspeed(IN_var1(int));`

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

`Sensor(IN_var1(int))`

### **Nome:** toque

**Tipo:** Leitura

**Retorno:** float

**Nº de parâmetros:** 1

**Código:** 

`SENSOR_var1(int)`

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

`RotateMotor(var1(String), var2(int), -var3(int));`

### **Nome:** escrever

**Tipo:** Escrita

**Retorno:** Void

**Nº de parâmetros:** 3

**Código:** 

`TextOut(var1(int), LCD_LINEvar2(int), var3(String));`


### **Nome:** escrevernumero

**Tipo:** Escrita

**Retorno:** Void

**Nº de parâmetros:** 3

**Código:**

`NumOut(var1(int), LCD_LINEvar2(int), var3(int));`



