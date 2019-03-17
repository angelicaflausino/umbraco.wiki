# Backoffice
***
É um painel administrativo com interface intuitiva. No começo é necessário compreender os termos e conceitos do framework para aprender navegar por diversas ferramentas e desenvolver seu site.

# Termos e Conceitos
***
## Section
É onde você executas tarefas específicas de cada seção (ou seja os Menus da Dashboard).

## Tree / Nodes
Praticamente cada seção possuí diversos elementos aninhados (nós) em sua estrutura, por exemplo na Seção Mídia, você verá Pastas (Árvore) nomeadas como Design e dentro dela Imagens (nós).

## Dashboard
É a visão principal do painel e é apresentado ao entrar em uma seção. Tem como objetivo mostrar informações para os usuários do sistema.

## Editor
São utilizados para editar documentos específicos como folha de estilos, html, macros e etc...

## Content
Na seção _Content_, cada item na árvore é chamado de _Content Node_. Cada _content node_ consiste em campos diferentes e cada um deles é definido por um _Document Type_

## Document Type
Define os tipos de nós do conteúdo Content Node, para que os usuários possam criar na árvore de conteúdo. Cada tipo de documento possui propriedades diferentes, como dados exemplo: Texto, números. As propriedades do tipo de documento definem o que poderá ser de desenvolvido pelo editor.

## Data Type
Cada propriedade do Document Type possui um tipo de dado que define o tipo de entrada permitida para essa propriedade. Como exemplo textos (strings), números, booleanos, cropper de imagem, etc...

## Property Editors
É utilizado pelo Data Types para inserir conteúdo no framework. Um exemplo é o Textarea. É possível ter muitos tipos de dados de textarea com diferentes configurações que usam o editor de propriedades Textarea.

## Media
São os recursos de imagens e vídeos que poderão ser utilizados e referenciado a partir do seu Content.

## Media Types
São similiares aos Document Types porém são utilizados para definir o tipo de mídia na seção Media, por padrão são File, Folder e Image (Arquivo, Pasta, Imagem).

## Members
É um tipo de usuário que possui acesso a área publica do website. Não confundir com users.

## Member Types
Define as propriedades do member (membro) como username, twitter, url do site.

## Templates
Define a marcação HTML do site e também produz os dados de seus Content Nodes

## Packages
São módulos e plugins externos que podem ser instalados no seu backoffice.

## Macros e Macro Parameter Editor
São componentes reutilizáveis de seu site. Macros podem ser configurados com parâmetros e utilizados nos editores de conteúdo, definidos pelo Macro parameter Editor.

## Users
É o usuário que possui acesso ao backoffice, mas não são membros. Podem ser gerenciados na seção User.

## Content Templates
Define o código base para um Content Node existente.





