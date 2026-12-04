# Tabela booleana

Na programação, o computador não entende "talvez" ou "mais ou menos". Para ele, tudo se resume a dois estados: verdadeiro ou falso.É exatamente isso que o tipo logico faz no Portugol.

Para tomar decisões (como verificar se um aluno passou de ano ou se um usuário pode entrar no sistema), usamos os Operadores Lógicos e a famosa tabela booleana.

## 1. Os 3 Operadores Lógicos Principais

No Portugol (tanto no VisualG quanto no Portugol Studio), temos três conectivos principais que combinam condições:
|  Operador  |  Nome  |  Como  pensar na vida real  |
|  :--:  |  :--:  |  :--:  |
|  e  |  Conjunção (AND)  |  aceita se TUDO for verdadeiro.  |
|  ou  |  Disjunção (OR)  |  Basta pelo menos um ser verdadeiro.  |
|  nao  |  Negação (NOT)  |  Inverte o valor (o que é verdadeiro vira falso, e vice-versa).  |

## 2. A Tabela Verdade na Prática

Imagine duas condições simples:

- Condição A: Tenho dinheiro
- Condição B: Está fazendo sol

Vamos ver o resultado final de cada combinação:

### A) Tabela do operador ```e``` (Exigente)
Exemplo: "Vou à praia se eu tiver dinheiro E estiver fazendo sol".
|  Condição A (Dinheiro)  |  Condição B (Sol)  |  Resultado (A e B)  |  Explicação  |
|  :--:  |  :--:  |  :--:  |  :--:  |
|  verdadeiro  |  verdadeiro  |  verdadeiro  |  Tenho dinheiro e tem sol: vou à praia!  |
|  verdadeiro  |  falso  |  falso  |  Tenho dinheiro, mas está chovendo: não vou.  |
|  falso  |  verdadeiro  |  falso  |  Tem sol, mas estou sem dinheiro: não vou.  |
|    falso    |    falso    |    falso    |    Sem dinheiro e chovendo: fico em casa.    |

**Regra de ouro do ```e```**: Só dá verdadeiro quando ambos são verdadeiro.

### B) Tabela do operador ```ou``` (Flexível)

Exemplo: "Vou pedir pizza se hoje for sexta-feira OU se eu estiver com muita fome."
|Condição A (Sexta-feira)|Condição B (Muita fome)|Resultado (A ou B)|Explicação|
|  :--:  |  :--:  |  :--:  |  :--:  |
|verdadeiro|verdadeiro|verdadeiro|É sexta e estou com fome: peço pizza!|
|verdadeiro|falso|verdadeiro|É sexta (já basta!): peço pizza.|
|falso|verdadeiro|verdadeiro|Não é sexta, mas estou com fome: peço pizza.|
|falso|falso|falso|Não é sexta e não estou com fome: não peço.|

**Regra de ouro do ```ou```**: Só dá falso quando ambos são falso.

### C) Tabela do operador  ```nao``` (Inversor)

O operador nao trabalha com apenas uma condição por vez, invertendo o resultado dela.

|Condição A|Resultado (nao A)|
|:--|:--:|
|verdadeiro|falso|
|falso|verdadeiro|

## 3. Aplicando no Código (Portugol Studio)Veja como o computador avalia essas tabelas dentro de um programa real de aprovação escolar:

``` portugol
programa

{
    funcao inicio()
    {
        real nota = 8.5
        inteiro faltas = 12
        logico bloqueado = falso

        // Para passar: nota >= 7 (verdadeiro) E faltas <= 15 (verdadeiro)
        se (nota >= 7.0 e faltas <= 15)
        {
            escreva("Aluno aprovado!\n")
        }

        // O operador 'nao' inverte 'falso' para 'verdadeiro'
        se (nao bloqueado)
        {
            escreva("Acesso ao boletim liberado.")
        }
    }
}

```
**Nota:** 
- ```e```: Só é verdadeiro se tudo for verdadeiro.
- ```ou```: É verdadeiro se qualquer um for verdadeiro.
- ```nao```: Troca o sinal lógico.
