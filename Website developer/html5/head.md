# Head - Cabeçalho de uma página html

Neste documento vamos abordar e explicar as tags suportadas no *head*, dessas tags estão:

- #### `<meta>`
**O que é**: define as propriedades da página como ```codificação de caracteres, descrição para motor de busca e escala para dispositivos moveis.```

**Como escrever**: Para criar uma tag *meta*, usamos da seguinte forma:
```html
<meta charset="uft-8"><!-- Define a codificação de caracteres -->

<meta name="viewport" content="width=device-width, initial-scale=1.0"><!-- Garante a responsividade do site em dispositivos moveis -->

<meta name="description" content="Texto de resumo..."><!-- Decrição do seu site -->

<meta name="author" content="Nome"><!-- Author ou criador do site -->
```

**Qual importância**: Como visto na descrição de cada tag, essas são importantes dentro de um *head*, sem elas poderá haver provlemas de sites não responsivos para diferente tela, navegador apresentando falhas entre outros problemas. Mas nesta parte não abordamos todos os *meta*, mais em frente durante a sua jornada aprenderá mas coisas novas relacionadas com tags. 

- #### `<base>`

**Oque é**: utilizada para apontar ao navegador o endereço que ele deve utilizar para fazer buscas de imagens, recursos e outros

**Como deve se utilizar**: O base deve ser criado apenas dentro do *head* e possuindo apenas uma tag base para cada folha.

``` html
<base href="https://www.seusite.com" target="_blank">
<!-- Href define o link o target define como será aberto cada link ou img, assumindo propriedade _blank abre em nova aba -->
```

- #### `<style>`

**O que é**: é utilizado para criar propriedades **Css** dentro da folha html.


- #### `<link>` 

**O que é**: Usado para ligar arquivos **.css**,**favicon** e **atom.xml** a pagina html.

- #### `<script>`

**O que é**: Utilizado de duas formas, pode ser usada para criar propriedades **JavaScript** ou ligar um arquivo **.js** ao html.

**Nota:** tags **<script>** possuem atributos como `src` que define a raiz do arquivo **.js** `type` que define o tipo de arquivo como *text/javascript* e o link possuem o `rel` que define a relação do arquivo se é uma imagem/icon, stylesheet e `type` a mesma definição do **<script>** mudando apenas para **text/css**.
