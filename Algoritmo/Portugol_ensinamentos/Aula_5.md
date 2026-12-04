# Estruturas condicionais

Imagine que você está caminhando para a escola ou para o trabalho e percebe nuvens escuras se formando no céu. Automaticamente, seu cérebro processa uma regra: "Se estiver chovendo, eu abro o guarda-chuva; senão, continuo caminhando normalmente".

Até agora, os nossos algoritmos eram como trens em um único trilho: começavam na primeira linha e seguiam em linha reta até a última, executando absolutamente tudo pelo caminho. No entanto, programas de verdade precisam ser inteligentes. Eles precisam reagir às ações do usuário, validar senhas, calcular descontos e mudar de rota conforme a situação.Neste capítulo, você aprenderá a dar "cérebro" aos seus códigos usando as estruturas condicionais em Portugol.

___

## A Base de Toda Decisão: Verdadeiro ou Falso

Para que um computador tome uma decisão, ele precisa fazer uma pergunta cuja resposta só pode ser Verdadeiro ```(verdadeiro)``` ou Falso ```(falso)```. Na programação, chamamos isso de expressão lógica.

Para construir essas perguntas, utilizamos dois grupos de ferramentas:

- Operadores Relacionais (Comparações)
Servem para comparar dois valores entre si:

| Operador | O que pergunta? | Exemplo prático | Resultado (se idade = 16) |
| :--: | :--: | :--: | :--: |
| == | É igual a? | idade == 18 | falso |
| != | É diferente de? | idade != 18 | verdadeiro |
| > | É maior que? | idade > 15 | verdadeiro |
| < | É menor que? | idade < 12 | falso |
| >= | É maior ou igual a? | idade >= 16 | verdadeiro |
| <= | É menor ou igual a? | idade <= 10 | falso |

**Atenção**: Um erro muito comum de iniciantes é confundir ```=``` com ```==```. No Portugol Studio, um sinal de igual ```(=)``` serve para guardar um valor na variável, enquanto dois sinais ```(==)```servem para comparar.

``` portugol
programa {
    funcao inicio() {
        real valorCompra
        
        escreva("Digite o valor total da sua compra: R$ ")
        leia(valorCompra)

        // O bloco abaixo só roda se a compra passar de 100 reais
        se (valorCompra > 100.0) {
            escreva("Parabéns! Você ganhou frete grátis!\n")
        }

        escreva("Obrigado por comprar connosco.")
    }
}

```

___

## Condicional Simples (se)

A estrutura ```se``` é a porta de entrada para a lógica de decisão. Ela cria um desvio no código que só será percorrido caso a condição seja verdadeira. Se for falsa, o programa ignora o bloco e segue a vida.

``` portugol
programa {
    funcao inicio() {
        real valorCompra
        
        escreva("Digite o valor total da sua compra: R$ ")
        leia(valorCompra)

        // O bloco abaixo só roda se a compra passar de 100 reais
        se (valorCompra > 100.0) {
            escreva("Parabéns! Você ganhou frete grátis!\n")
        }

        escreva("Obrigado por comprar conosco.")
    }
}
```

___

## Condicional Composta (se / senao)

Na maioria das vezes, queremos que o programa faça uma coisa se a condição for verdadeira, e outra coisa diferente se ela for falsa. É aqui que entra o senao, formando uma encruzilhada de dois caminhos mutuamente exclusivos (o programa nunca executará os dois ao mesmo tempo).

``` portugol
programa {
    funcao inicio() {
        cadeia senhaDigitada
        cadeia senhaCorreta = "portugol123"

        escreva("Digite sua senha de acesso: ")
        leia(senhaDigitada)

        se (senhaDigitada == senhaCorreta) {
            escreva("Acesso liberado! Bem-vindo ao sistema.")
        } senao {
            escreva("Acesso negado! Senha incorreta.")
        }
    }

}
```

___

## Condicional Encadeada (se / senao se / senao)

E quando a vida não se resume a apenas "sim" ou "não"? Imagine um sistema escolar onde o aluno pode ser aprovado, ficar em recuperação ou ser reprovado. Para testar múltiplas faixas de valores em sequência, encadeamos condições usando o senao se.

O computador testa de cima para baixo. Assim que encontra a primeira condição verdadeira, ele executa aquele bloco e ignora todo o restante da estrutura.

``` portugol

programa {
    funcao inicio() {
        real media

        escreva("Informe a média final do aluno: ")
        leia(media)

        se (media >= 7.0) {
            escreva("Situação: APROVADO!")
        } senao se (media >= 5.0) {
            escreva("Situação: EM RECUPERAÇÃO.")
        } senao {
            escreva("Situação: REPROVADO.")
        }
    }
}

```

___

## Estrutura (escolha / caso)

Quando você precisa comparar uma mesma variável com vários valores exatos — como em um menu de atendimento telefônico ou seleção de personagens de um jogo — usar muitos senao se deixa o código repetitivo.

A estrutura escolha resolve isso de forma elegante:

``` portugol
programa {
    funcao inicio() {
        inteiro opcao

        escreva("=== MENU DE ATENDIMENTO ===\n")
        escreva("1 - Consultar saldo\n")
        escreva("2 - Fazer transferência\n")
        escreva("3 - Falar com atendente\n")
        escreva("Escolha uma opção: ")
        leia(opcao)

        escolha (opcao) {
            caso 1:
                escreva("Seu saldo atual é de R$ 450,00.")
                pare
            caso 2:
                escreva("Iniciando módulo de transferência...")
                pare
            caso 3:
                escreva("Aguarde na linha, vamos transferir sua chamada.")
                pare
            caso contrario:
                escreva("Opção inválida! Tente novamente.")
        }
    }
}
```

___

**Nota** Nunca se esqueça do comando ```pare``` ao final de cada caso. Sem ele, o Portugol continuará executando os casos de baixo mesmo sem eles terem sido escolhidos!

___

## Resumo

Expressões lógicas usam operadores relacionais (==, >, <, etc.) e lógicos (e, ou, nao) para retornar verdadeiro ou falso.

**se** executa um código apenas quando a condição é verdadeira.

**se** / **senao** divide o fluxo em dois caminhos opostos.

**senao** se permite testar várias condições em cadeia.

**escolha** / **caso** é a melhor opção para menus e valores fixos.
