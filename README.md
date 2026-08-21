# Exercício Sass

Esse projeto é uma página de produtos usada como exercício para praticar Sass. Diferente de outros exercícios da EBAC que usam Gulp ou Grunt como intermediário, aqui a compilação do Sass para CSS é feita direto pela própria ferramenta, rodando em modo watch, sem nenhuma camada extra de automação por cima.

O aprendizado principal foi entender a sintaxe moderna do Sass com `@use` no lugar do `@import` antigo, o que muda a forma de organizar o projeto: em vez de jogar tudo solto, separei as configurações (reset e variáveis de cor, fonte e breakpoints) numa pasta própria e importei elas como módulos dentro do arquivo principal. Também usei mixins pela primeira vez de um jeito mais elaborado, criando um `botaoVerde` que recebe parâmetros com valor padrão para a cor normal e a cor do hover, e reaproveitando ele nos botões da página. Dá pra ver nesse projeto a diferença de organizar estilos como um programador organizaria código: variáveis namespaced, partials separados por responsabilidade e um mixin reutilizável no lugar de repetir regras CSS.

Tecnologias e ferramentas usadas: Sass (Dart Sass), sistema de módulos `@use`, mixins e HTML.
