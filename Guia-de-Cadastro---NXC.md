### Informações gerais sobre a linguagem
**Nome:** NXC

**Robô associado:** Lego Mindstorms NXT

**Descrição:** Linguagem baseada em C utilizada para programação de robôs Lego MindStorms NXT.

### Compilação e envio
**Código de compilação:** 
`diretorio/nbc diretorio/nomedoprograma.nxc -O=diretorio/nomedoprograma.rxe`

**Extensão da linguagem:** nxc

**Extensão do código enviado:** nxc

**Chamada de sistema para envio:** `diretorio/nbc.exe -d diretorio/nomedoprograma.nxc`


### Cabeçalho e rodapé
Para um cadastro básico desta linguagem essas informações não são necessárias.

### Função principal e procedimentos
**Declaração da função principal:** task main(){comandos}

**Declaração de outras funções:** task funcao(){comandos}

**Chama de funções:** funcao();

### Tipos de dados
**Declaração de texto:** string variavel = "valor";

**Declaração de número:** float variavel = valor;

**Declaração de booleano:** bool variavel = valor;

**Verdadeiro:** true

**Falso:** false

###Operadores lógicos e relacionais

**e:** &&

**ou:** ||

**!:** !

**=:** ==

**!=:** !=

**>:** >

**>=:** >=

**<:** <

**<=:** <=

###Estruturas de controle de fluxo

**Se:** 

if (condicao) {
  comandos1
}
else {
  comandos2
}

