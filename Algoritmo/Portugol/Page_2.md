# Introdução à Lógica de Programação e Algoritmos

## O que é Lógica de Programação?

Antes de escrever qualquer linha de código, é preciso aprender a pensar como um programador.
A lógica de programação é uma técnica de encadear pensamentos para atingir determinado objetivo de forma consistente, sequencial e sem ambiguidades.
No dia a dia, usamos lógica intuitivamente: você não calça os sapatos antes de colocar as meias.
Na computação, a máquina não possui intuição; ela executa exatamente o que foi ordenado, na ordem exata em que foi escrita.

## O que é Algoritmo?
Um algoritmo é uma sequência finita, lógica e bem definida de passos ou instruções criadas para resolver um problema específico ou executar uma tarefa.
Todo algoritmo funciona sob um fluxo clássico de três etapas:

- Entrada (Input):Os dados necessários para iniciar o processo.
- Processamento: As operações, cálculos ou decisões realizadas com os dados de entrada.
- Saída (Output):O resultado final obtido após o processamento.

Exemplo do Cotidiano: Fazer Café
1. Entrada: Água, pó de café, filtro, cafeteira.
2. Processamento: Colocar a água no reservatório, posicionar o filtro, adicionar o pó de café e ligar a cafeteira.
3. Saída: Café pronto para beber.

## O que é Pseudocódigo?

O pseudocódigo(também conhecido como "linguagem estruturada") é uma forma genérica de escrever um algoritmo utilizando a língua nativa do programador (como o português), misturada com estruturas lógicas próximas às linguagens de programação reais.
Ele serve como um rascunho inteligente: permite que você se concentre apenas na resolução do problema lógico, sem se preocupar com regras de classificação ou comandos em inglês de linguagens como Python, Java ou C.

## O que é Portugol?(Linguagem selecionada)

Portugal é a implementação prática mais famosa do pseudocódigo em língua portuguesa (a palavra vem da particular de Português + Al gol + P ascal).
Criado para fins didáticos, o Portugol possui regras claras e ferramentas gratuitas que permitem não apenas escrever o pseudocódigo, mas também repeti-lo e testá-lo no computador, vendo na prática se a sua lógica funciona.

# Variáveis, Tipos de Dados e Atribuição
## O que são Variáveis?

Para que um computador processe informações, ele precisa guardá-las temporariamente na memória RAM.
Uma variável é um espaço reservado na memória do computador, identificado por um nome, que serve para armazenar um dado que pode mudar de valor durante a execução do algoritmo.
Imagine uma variável como uma caixa etiquetada :O nome da variável é a etiqueta colada na caixa (ex: idade).O valoré o que está guardado dentro da caixa (ex: 16).Ou tipo de dadodefina o formato da caixa (o que ela aceita salvar).

Regras para nomear variáveis:

- Devem começar com uma letra.
- Não pode conter espaços em branco (use sublinhado: nota_final).
- Não deve ter acentos ou caracteres especiais ( @, #, %).
- Não podem ser palavras reservadas da linguagem (como inicio, inteiro, se).

## Tipos de Dados Básicos
No Portugol, cada variável precisa ter um tipo definido antes de ser usado.
Os quatro tipos primitivos fundamentais são:

- Tipo no Português: O que armazena: Exemplos de valores inteiroNúmeros inteiros (positivos, negativos ou zero), sem casas decimais.10, -5, 0,2026realNúmeros reais (com casas decimais). Usa-se ponto ( .) no lugar da vírgula.7.5, 3.14, -12.80,1.75cadeiaSequências de caracteres (textos, palavras, frases). Sempre entre aspas duplas."Maria", "Olá, mundo!","Rua A, 123"caracterApenas um único caractere (letra, número ou símbolo). Entre aspas simples.'A', 'S', '9','@'logicoValores booleanos que representam apenas duas condições: verdadeiro ou falso.verdadeiro,falsoO que é Atribuição?Atribuição é o ato de guardar um valor dentro de uma variável. No Portugol (estilo Portugol Studio), utilizamos o sinal de igual ( =) ou uma seta apontando para a esquerda ( <-no estilo VisuAlg).O sentido da leitura é sempre da direita para a esquerda: o resultado da expressão à direita é armazenado na variável à esquerda.Trecho de código// Exemplos de atribuição (Padrão Portugol Studio)
nome = "Lucas"
idade = 17
media = (8.0 + 7.0) / 2
aprovado = verdadeiro
Capítulo 3: Estrutura de um Algoritmo em PortuguêsTodo algoritmo escrito em Português segue uma anatomia organizada. Abaixo está a estrutura padrão (utilizando a sintaxe moderna do Portugol Studio ):Trecho de códigoprograma
{
    // 1. Área principal de execução do código
    funcao inicio()
    {
        // 2. Declaração de variáveis (Tipo + Nome)
        cadeia nome
        inteiro ano_nascimento, ano_atual, idade

        // 3. Entrada de dados (Comandos de escrita e leitura)
        escreva("Digite o seu nome: ")
        leia(nome)

        escreva("Digite o ano em que você nasceu: ")
        leia(ano_nascimento)

        // 4. Processamento (Atribuição e cálculos)
        ano_atual = 2026
        idade = ano_atual - ano_nascimento

        // 5. Saída de dados (Exibição do resultado)
        escreva("\nOlá, ", nome, "! Em ", ano_atual, " você completa ", idade, " anos.")
    }
}
Entendendo cada bloco do código:programa { ... }: Delimita onde o algoritmo começa e termina. Tudo deve estar dentro dessas chaves.funcao inicio() { ... }: É o ponto de partida. Quando você aperta "Executar", o computador procura imediatamente por essa função para começar a ler as linhas de cima para baixo.//: Indica um comentário. O computador ignora tudo o que vem depois das barras duplas; servem apenas para humanos documentam o código.escreva(...): Comando de saída. Mostra textos ou valores de variáveis ​​na tela do usuário.leia(...): Comando de entrada. Pause o programa, espere o usuário digitar algo no teclado e guarde o valor dentro da variável indicada entre parênteses.Exercício Prático Guiado: Calculadora de Média EscolarPara consolidar tudo o que você viu neste e-book, analise o pseudocódigo completo abaixo, que resolve um problema real: calcular a média de duas notas de um aluno.Trecho de códigoprograma
{
    funcao inicio()
    {
        // Declaração das variáveis
        cadeia aluno
        real nota1, nota2, media

        // Cabeçalho visual
        escreva("=== SISTEMA DE NOTAS ===\n")

        // Coleta de dados (Entrada)
        escreva("Nome do aluno: ")
        leia(aluno)

        escreva("Digite a primeira nota: ")
        leia(nota1)

        escreva("Digite a segunda nota: ")
        leia(nota2)

        // Cálculo da média (Processamento)
        media = (nota1 + nota2) / 2

        // Exibição do resultado (Saída)
        escreva("\n--- BOLETIM ---\n")
        escreva("Aluno: ", aluno, "\n")
        escreva("Média Final: ", media, "\n")
    }
}
