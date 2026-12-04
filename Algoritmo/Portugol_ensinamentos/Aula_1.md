# Entrada, processamentos e saida

O cérebro de um computador funciona basicamente através de três etapas fundamentais:

- **Entrada** (receber dados)

- **Processamento** (calcular e tomar decisões)

- **Saída** (mostrar o resultado).

No Portugol, estruturamos essa lógica para que o computador saiba exatamente o que fazer.

## Entrada de Dados

O computador não sabe nada até que você diga a ele.

A **Entrada** é o momento em que o programa recebe informações de fora (do teclado, mouse, microfone ou arquivo) e as guarda em variáveis (pequenas "caixas" na memória).

No Portugol: Usamos o comando ```leia()```.
  
**Exemplo**: ```leia(nota)``` O computador pausa, espera você digitar um número e guarda esse valor dentro da caixa chamada nota.

## Processamento

É aqui que o "cérebro" (a CPU) realmente trabalha.

O computador pega os dados guardados nas variáveis para fazer contas matemáticas ou tomar decisões lógicas baseadas em condições.

- Cálculos: Somar notas, calcular descontos, converter moedas ```media = (nota1 + nota2) / 2```.

- Tomadas de Decisão: O computador avalia se algo é verdadeiro ou falso para escolher qual caminho seguir. No Portugol, usamos as palavras ```se``` e ```senao```.

## Saída de Dados

Depois de calcular ou decidir, o computador precisa mostrar a resposta para o usuário (na tela, na impressora ou em um som).

No Portugol: Usamos o comando ```escreva()```.

Exemplo: ```escreva("Aprovado!")``` — Exibe a mensagem na tela.

 ```$
 ## Resumo
 
 No portugol existe três etapas de decisão, **Entrada, Processamento e Saida**.
 
 Cada uma delas possui o seu comnado para executar sendo:
 
 - **Entrada**```leia(tipo_valor)```: usado para armazenar um tipo de dados dentro de uma variavel.
 
 - **Processamento**```soma= 1 + 1```: ele toma a decisão fazendo assim uma soma ou uma decisão.
 
 - **Saida**```escreva("texto" ou Valor)```: escreve o texto na tela indicado pelo usuario ou de uma variavel.
```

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
