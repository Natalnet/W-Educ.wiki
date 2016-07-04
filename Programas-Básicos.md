#  Programas básicos em R-Educ / CV3

Os programas apresentados neste tópico foram feitos para um robô móvel com três rodas sendo duas delas conectadas diretamente a motores. Os motores devem estar nas portas B e C.

## Ir para frente por 2 segundos

```
inicio
    frente(bc, 100, 2000)
fim
```

## Ir para trás por 2 segundos

```
inicio
    tras(bc, 100, 2000)
fim
```

## Ir para frente por 2 rotações

```
inicio
    frenterotacao(bc, 100, 360)
fim
```

## Ir para trás por 2 rotações

```
inicio
    trasrotacao(bc, 100, 360)
fim
```

## Imprimir uma saudação na tela

```
inicio
    escrever(1, 2, "Boa tarde!")
fim
```

## Imprimir um número na tela

```
inicio
    escrevernumero(1, 2, 3)
fim
```

## Ir para frente por uma rotação e girar em torno do eixo por 1 segundo

```
inicio
    frenterotacao(bc, 100, 360)
    girar(b, 100, c, 100, 1000)
fim
```

## Ir para frente se o sensor de toque na porta dois estiver pressionado.

```
inicio
    definirtoque(2)
    se (toque=1) entao {
        frente(bc, 100, 2000)
    }
    terminartoque()
fim
```



#  Programas básicos em R-Educ / NXC

Os programas apresentados neste tópico foram feitos para um robô móvel com três rodas sendo duas delas conectadas diretamente a motores. Os motores devem estar nas portas B e C.

## Ir para frente por 2 segundos

```
inicio
    frente(bc, 100, 2000)
fim
```

## Ir para trás por 2 segundos

```
inicio
    tras(bc, 100, 2000)
fim
```

## Ir para frente por 2 rotações

```
inicio
    frenterotacao(bc, 100, 360)
fim
```

## Ir para trás por 2 rotações

```
inicio
    trasrotacao(bc, 100, 360)
fim
```

## Imprimir uma saudação na tela

```
inicio
    escrever(1, 2, "Boa tarde!")
fim
```

## Imprimir um número na tela

```
inicio
    escrevernumero(1, 2, 3)
fim
```
