# O cerebro do computador(Dados e tomadas de decisao)

## Índice

1. [Entrada, Processamento e saida](#entrada-processamentos-e-saida)
    - [Entrada de dados](#entrada-de-dados)
    - [Processamento](#processamento)
    - [Saida de dados](#saída-de-dados)
2. [Variaveis e constantes](#variaveis-e-constantes)
    - [O que é uma variável](#o-que-é-uma-variável-)
    - [O que é uma constante](#o-que-é-uma-constante)
3. [Estrutura de um programa em portugol](#Estrutura-de-um-programa-em-portugol)
---

## Entrada, processamentos e saida

O cérebro de um computador funciona basicamente através de três etapas fundamentais: 

- **Entrada** (receber dados)

- **Processamento** (calcular e tomar decisões)

- **Saída** (mostrar o resultado).

No Portugol, estruturamos essa lógica para que o computador saiba exatamente o que fazer.

### Entrada de Dados

O computador não sabe nada até que você diga a ele.

A **Entrada** é o momento em que o programa recebe informações de fora (do teclado, mouse, microfone ou arquivo) e as guarda em variáveis (pequenas "caixas" na memória).

No Portugol: Usamos o comando ```leia()```.
  
  - **Exemplo**: ```leia(nota)``` O computador pausa, espera você digitar um número e guarda esse valor dentro da caixa chamada nota.

### Processamento

É aqui que o "cérebro" (a CPU) realmente trabalha. 

O computador pega os dados guardados nas variáveis para fazer contas matemáticas ou tomar decisões lógicas baseadas em condições.

- Cálculos: Somar notas, calcular descontos, converter moedas ```media = (nota1 + nota2) / 2```.

- Tomadas de Decisão: O computador avalia se algo é verdadeiro ou falso para escolher qual caminho seguir. No Portugol, usamos as palavras ```se``` e ```senao```.

### Saída de Dados

Depois de calcular ou decidir, o computador precisa mostrar a resposta para o usuário (na tela, na impressora ou em um som).

No Portugol: Usamos o comando ```escreva()```.

Exemplo: ```escreva("Aprovado!")``` — Exibe a mensagem na tela.

 ``` portugol
 ## Resumo
 
 No portugol existe três etapas de decisão, **Entrada, Processamento e Saida**.
 
 Cada uma delas possui o seu comnado para executar sendo:
 
 - **Entrada**```leia(tipo_valor)```: usado para armazenar um tipo de dados dentro de uma variavel.
 
 - **Processamento**```soma= 1 + 1```: ele toma a decisão fazendo assim uma soma ou uma decisão.
 
 - **Saida**```escreva("texto" ou Valor)```: escreve o texto na tela indicado pelo usuario ou de uma variavel.
```
## Variaveis e constantes

## **O que é uma Variável?**

Uma variável é um espaço na memória do computador criado para guardar um valor que pode mudar ao longo do tempo (por exemplo: a pontuação de um jogo, a idade de uma pessoa, o dinheiro na conta).

**Como funciona**: Você dá um nome para a caixa, define que tipo de dado ela vai guardar e pode alterar o valor dela quantas vezes precisar enquanto o programa roda.

**Os Principais Tipos de Dados no Portugol**:

Antes de criar uma variável, precisamos dizer ao computador qual é o tipo dela para ele saber quanta memória reservar:

- **inteiro**: Numeros inteiros sem virgula ```inteiro ano = 2026```

- **real**: Numeros decimais ```real preco = 19.99```

- **cadeia**: Textos e frases ```cadeia Texto = "Bem vindo ao curso Portugol```

- **caracter**: Apenas uma letra ou um simbolo ```caracter sexo = 'm'```

- **logico**:Valores verdadeiros ou falso ```logico sexo = verdadeiro```

## **O que é uma Constante?**

Uma constante também é um espaço na memória, mas com uma regra rígida:*o valor nunca muda depois que é definido*.

Se você tentar alterar o valor dela durante o programa, o computador dá um erro.

**Para que serve**: Usada para valores fixos que não mudam nunca **(como o número \pi (Pi) = 3.14**, o valor do salário mínimo atual, ou o número de meses em um ano = 12).

**No Portugol**: Usamos a palavra ```const``` antes de declarar o dado.

**Exemplo**: ```const real PI = 3.1416```

## Estrutura de um programa em portugol

Todo programa escrito em Portugol (seguindo o padrão do Portugol Studio) segue uma "esqueleto" ou estrutura padrão obrigatória. 

Pense nisso como as regras de formatação de uma redação: se faltar uma parte, o computador não entende.

Veja a estrutura fundamental:

``` portugol

programa

{
  funcao inicio()
    {
        // 1. ÁREA DE DECLARAÇÃO DE VARIÁVEIS
        // Exemplo: inteiro idade
        
        // 2. ÁREA DE COMANDOS (O que o programa faz passo a passo)
        // Exemplo: escreva("Olá, mundo!")
    }
}

```