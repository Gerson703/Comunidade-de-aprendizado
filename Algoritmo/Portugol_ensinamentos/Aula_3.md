# Tipos primitivos

Os tipos primitivos do Portugol definem quais valores uma variável pode armazenar e quais operações podem ser feitas com ela.

| Tipo | O que armazena | Exemplo |
| :--- | :---: | ---: |
| inteiro | Números inteiros (positivos, negativos ou zero), sem casas decimais | 10;-5;0 |
| real | | Números com casas decimais (ponto flutuante) ou inteiros | 3.14;-0.5;10.0  |
| caracter | Apenas um único símbolo, letra, número ou espaço, entre aspas simples. | 'A', '7', '@', ' ' |
| cadeia | Sequência de vários caracteres (textos, palavras ou frases), entre aspas duplas | "Olá, mundo!", "Portugol"  |
| logico | Apenas dois estados possíveis: verdadeiro ou falso. | verdadeiro, falso |

Exemplo prático
``` portugol
programa
{
    funcao inicio()
    {
        inteiro idade = 16
        real altura = 1.75
        caracter inicial = 'M'
        cadeia nome = "Maria"
        logico aprovado = verdadeiro
    }
}
```

**Observação**: No VisualG, o tipo **cadeia** é chamado de caractere (*usado tanto para uma letra quanto para textos inteiros*), e os valores lógicos são escritos em **maiúsculo** (*VERDADEIRO e FALSO*).
