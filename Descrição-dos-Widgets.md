Abaixo você verá a descrição e a organização dos widgets em cada tela do protótipo.

## Index

![image](https://github.com/SamuelVasconcelos-Br/Sandalias/assets/87132700/d085128c-120e-4aef-b55a-29d79e8ca7c4)

### 1 - Column:
O widget **Column** organiza seus filhos verticalmente em uma coluna. É usado para alinhar e distribuir widgets um abaixo do outro.
- 📋 Column:
  - mainAxisAlignment: Define como os filhos devem ser alinhados ao longo do eixo principal (vertical).
  - crossAxisAlignment: Define como os filhos devem ser alinhados ao longo do eixo cruzado (horizontal).

### 2 - Image.asset
O widget **Image.asset** é utilizado para exibir uma imagem a partir dos ativos do aplicativo. Carrega imagens armazenadas localmente no diretório de ativos do projeto.
  - 🖼️ Image.asset:
    - name: O caminho da imagem.
    - width e height: Definem as dimensões da imagem.
    - fit: Define como a imagem deve ser ajustada dentro do contêiner.

### 3 - Common button:
O widget **ElevatedButton** é um botão elevado que geralmente é usado para ações primárias. Possui um efeito de sombra que o destaca do plano de fundo.
  - 🛑 Common button:
    - onPressed: A função a ser chamada quando o botão é pressionado.
    - child: O conteúdo do botão, geralmente um texto ou ícone.

## Beach pages

![image](https://github.com/SamuelVasconcelos-Br/Sandalias/assets/87132700/05d2e701-c5e0-42be-80cc-8ed980c18bc1)

### 1 - AppBar:
O widget **AppBar** é uma barra de aplicação que normalmente aparece no topo da tela. Ele pode conter um título, ícones de ações, botões de navegação e mais.
  - 📜 AppBar:
    - title: O título da barra de aplicação.
    - actions: Ícones de ação que aparecem à direita da barra.

### 2 - Icons:
O widget **Icons** é uma classe que fornece ícones prontos para uso. É frequentemente utilizado junto com widgets como Icon ou IconButton.
 - 🖼️ Icons:
   - Não possui parâmetros específicos, pois é uma classe estática que contém uma grande variedade de ícones.

### 3 - NavigationBar:
O widget **NavigationBar** é uma barra de navegação que aparece na parte inferior da tela, permitindo alternar entre diferentes seções da aplicação.
  - 🚥 NavigationBar:
    - items: Os itens de navegação que aparecem na barra.
    - onTap: A função a ser chamada quando um item é selecionado.

### 4 - NavigationDrawer:
O widget **NavigationDrawer** é um painel deslizante que aparece do lado esquerdo ou direito da tela e contém links de navegação.
  - 🗄️ NavigationDrawer:
     - Não possui parâmetros específicos, pois geralmente é personalizado com outros widgets, como ListTile.

### 5 - Badge:
O widget **Badge** é usado para exibir uma pequena notificação ou contador de itens sobre outro widget, como um ícone.
  - 🛡️ Badge:
    - Não possui parâmetros específicos, pois geralmente é uma composição de outros widgets, como CircleAvatar e Text.

### 6 - Card:
O widget **Card** é um contêiner com bordas arredondadas e uma sombra, usado para agrupar informações relacionadas.
  - 🃏 Card:
    - Não possui parâmetros específicos, pois é um contêiner genérico que pode conter qualquer tipo de widget.

### 7 - Image.asset:
O widget **Image.asset** exibe uma imagem a partir dos ativos do aplicativo.
  - 🖼️ Image.asset:
    - name: O caminho da imagem.
    - width e height: Definem as dimensões da imagem.

## Trilhas

![image](https://github.com/SamuelVasconcelos-Br/Sandalias/assets/87132700/2f4a23be-ff0f-4ecf-97c5-33c75fded9ca)

### 1 - Text:
O widget **Text** é utilizado para exibir uma string de texto na interface do usuário. Ele pode ser personalizado com diferentes estilos, tamanhos, cores e alinhamentos.
  - 📝 Text:
    - style: Define o estilo do texto, como cor, tamanho da fonte e peso.
    - textAlign: Define o alinhamento do texto na tela.

### 2 - AppBar:
O widget **AppBar** representa uma barra de aplicação que normalmente é posicionada na parte superior da tela. Ela geralmente contém um título, ícones de ação e pode ser personalizada conforme necessário.
  - 📜 AppBar:
    - title: O título da barra de aplicação.
    - actions: Ícones de ação que aparecem à direita da barra.

### 3 - NavigationBar:
O widget **NavigationBar** é uma barra de navegação que geralmente é posicionada na parte inferior da tela. Ele permite que os usuários alternem entre diferentes seções da aplicação.
  - 🚥 NavigationBar:
    - items: Os itens de navegação que aparecem na barra.
    - onTap: A função a ser chamada quando um item é selecionado.

### 4 - Badge:
O widget **Badge** é usado para exibir uma pequena notificação ou contador sobre outro widget, como um ícone.
  - 🛡️ Badge:
    - Não possui parâmetros específicos, pois geralmente é uma composição de outros widgets, como CircleAvatar e Text.

### 5 - Image.asset:
O widget **Image.asset** é utilizado para exibir uma imagem que é carregada a partir dos ativos do aplicativo. Ele permite exibir imagens armazenadas localmente no diretório de ativos do projeto.
  - 🖼️ Image.asset:
    - name: O caminho da imagem.
    - width e height: Definem as dimensões da imagem.

## Informações

![image](https://github.com/SamuelVasconcelos-Br/Sandalias/assets/87132700/4aef9f9e-cd84-448e-85ca-9e62a1ec258f)

### 1 - Text:
O widget **Text** é utilizado para exibir uma string de texto na interface do usuário. Ele pode ser personalizado com diferentes estilos, tamanhos, cores e alinhamentos.
  - 📝 Text:
    - style: Define o estilo do texto, como cor, tamanho da fonte e peso.
    - textAlign: Define o alinhamento do texto na tela.

### 2 - Icons:
O widget **Icons** é uma classe que fornece uma coleção de ícones prontos para uso em aplicativos Flutter. Eles podem ser utilizados em conjunto com outros widgets, como Icon ou IconButton.
  - 🖼️ Icons:
    - Não possui parâmetros específicos, pois é uma classe estática que contém uma grande variedade de ícones.

### 3 - AppBar:
O widget **AppBar** representa uma barra de aplicação que normalmente é posicionada na parte superior da tela. Ela geralmente contém um título, ícones de ação e pode ser personalizada conforme necessário.
  - 📜 AppBar:
    - title: O título da barra de aplicação.
    - actions: Ícones de ação que aparecem à direita da barra.

### 4 - NavigationBar:
O widget **NavigationBar** é uma barra de navegação que geralmente é posicionada na parte inferior da tela. Ele permite que os usuários alternem entre diferentes seções da aplicação.
  - 🚥 NavigationBar:
    - items: Os itens de navegação que aparecem na barra.
    - onTap: A função a ser chamada quando um item é selecionado.

### 5 - Badge:
O widget **Badge** é usado para exibir uma pequena notificação ou contador sobre outro widget, como um ícone.
  - 🛡️ Badge:
    - Não possui parâmetros específicos, pois geralmente é uma composição de outros widgets, como CircleAvatar e Text.

### 6 - Image.asset:
O widget **Image.asset** é utilizado para exibir uma imagem que é carregada a partir dos ativos do aplicativo. Ele permite exibir imagens armazenadas localmente no diretório de ativos do projeto.
  - 🖼️ Image.asset:
    - name: O caminho da imagem.
    - width e height: Definem as dimensões da imagem.

## Espécies

![image](https://github.com/SamuelVasconcelos-Br/Sandalias/assets/87132700/37a35418-681a-4f74-ba24-e3cd2aef075d)

### 1 - Grid View:
O widget **Grid View** é usado para exibir uma grade de itens em uma disposição bidimensional. É especialmente útil para exibir grandes quantidades de itens de forma organizada, como galerias de imagens ou layouts de grade.
  - 📦 Grid View:
    - crossAxisCount: O número de células em uma linha da grade.
    - children: A lista de widgets a serem exibidos na grade.

### 2 - AppBar:
O widget **AppBar** representa uma barra de aplicação que normalmente é posicionada na parte superior da tela. Ela geralmente contém um título, ícones de ação e pode ser personalizada conforme necessário.
  - 📜 AppBar:
    - title: O título da barra de aplicação.
    - actions: Ícones de ação que aparecem à direita da barra.

### 3 - NavigationBar:
O widget **NavigationBar** é uma barra de navegação que geralmente é posicionada na parte inferior da tela. Ele permite que os usuários alternem entre diferentes seções da aplicação.
  - 🚥 NavigationBar:
    - items: Os itens de navegação que aparecem na barra.
    - onTap: A função a ser chamada quando um item é selecionado.

### 4 - Badge:
O widget **Badge** é usado para exibir uma pequena notificação ou contador sobre outro widget, como um ícone.
  - 🛡️ Badge:
    - Não possui parâmetros específicos, pois geralmente é uma composição de outros widgets, como CircleAvatar e Text.

### 5 - Image.asset:
O widget **Image.asset** é utilizado para exibir uma imagem que é carregada a partir dos ativos do aplicativo. Ele permite exibir imagens armazenadas localmente no diretório de ativos do projeto.
  - 🖼️ Image.asset:
    - name: O caminho da imagem.
    - width e height: Definem as dimensões da imagem.

## Animals

![image](https://github.com/SamuelVasconcelos-Br/Sandalias/assets/87132700/10f898c1-8852-4807-a7ab-9bbf1185e311)

### 1 - AppBar:
O widget **AppBar** é uma barra de aplicação que normalmente aparece na parte superior da tela. Ele pode conter um título, ícones de ação e pode ser personalizado de várias maneiras para se adequar ao design do aplicativo.
  - 📜 AppBar:
    - title: O título da barra de aplicação.
    - actions: Ícones de ação que aparecem à direita da barra.

### 2 - NavigationBar:
O widget **NavigationBar** é uma barra de navegação que geralmente é posicionada na parte inferior da tela. Ele permite que os usuários alternem entre diferentes seções da aplicação de forma rápida e intuitiva.
  - 🚥 NavigationBar:
    - items: Os itens de navegação que aparecem na barra.
    - onTap: A função a ser chamada quando um item é selecionado.

### 3 - Badge:
O widget **Badge** é usado para exibir uma pequena notificação ou contador sobre outro widget, como um ícone, para indicar a presença de novos itens ou eventos importantes.
  - 🛡️ Badge:
    - Não possui parâmetros específicos, pois geralmente é uma composição de outros widgets, como CircleAvatar e Text.

### 4 - Image.asset:
O widget **Image.asset** é utilizado para exibir uma imagem que é carregada a partir dos ativos do aplicativo. Elepermite exibir imagens armazenadas localmente no diretório de ativos do projeto.
  - 🖼️ Image.asset:
    - name: O caminho da imagem.
    - width e height: Definem as dimensões da imagem.

### 5 - Card:
O widget **Card** é um contêiner que geralmente é usado para agrupar informações relacionadas. Ele fornece uma aparência elevada, com bordas arredondadas e uma sombra, destacando seu conteúdo.
  - 🃏 Card:
    - Não possui parâmetros específicos, pois é um contêiner genérico que pode conter qualquer tipo de widget.