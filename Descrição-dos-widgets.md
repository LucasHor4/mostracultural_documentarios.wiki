# Logo abaixo segue a legenda/descrição dos widgets apresentados no projeto, organizados de acordo da legenda enumerada do protótipo:

***

### 1 – Text
Será usado para exibir texto na interface do usuário. Perceba que ele aparece em quase todos os elementos, de fato um dos mais importantes do app.

Principais parâmetros:
* data: Texto a ser exibido.
* style: Define o estilo do texto (fonte, cor, tamanho).

***


### 2 – Image
Será utilizado para exibir imagens na interface do usuário, esse widget é essencial para conteúdos visuais, como fotos, ícones e logotipos. A partir dele temos uma maneira simples e eficaz de adicionar esses elementos.

Principais parâmetros:
* image: Um objeto do tipo ImageProvider que define a imagem a ser exibida.
* fit: Define como a imagem se adapta ao tamanho do container (cobertura, repetição, etc).


***

### 3 – IconButton
O IconButton é usado para criar um botão que exibe um ícone como seu conteúdo principal. No app será usado para voltar para editar a imagem de perfil do usuário e para retomar a m documentário que estava assistindo.

Principais parâmetros:
* icon: Widget do ícone exibido no botão.
* onPressed: Função chamada quando o botão é pressionado.


***

### 4 – TextButton
Esse é a mesma proposta do IconButton, porém o seu conteúdo principal será um texto, e no nosso app servirá para acessar a pesquisa e as configurações.

Principais parâmetros:
* onPressed: Função chamada quando o botão é pressionado.
* child: Widget filho que define o conteúdo do texto do botão.


***

### 5 – Container
Simples e muito útil, um elemento de layout que permite posicionar outros widgets dentro dele, contando com personalizações como, preenchimento, altura e largura, margens e outras propriedades visuais. No app será usado em conjunto com o Text, para que o texto fique destacado com esse contêiner atrás dele.

Principais parâmetros:
* child: Widget filho que o Container irá conter.
* color: Cor de fundo do Container.
* padding: Espaçamento interno.
* margin: Espaçamento externo.


***

### 6 – ListView
O ListView será de grande importância para o app, ele é usado para exibir uma lista de widgets, nesse caso haverá o Widget Text para que o usuário escolha o idioma que será utilizado no app, já que nosso app contará com 3 idiomas.

Principais parâmetros:
* children: Lista de widgets filhos a serem exibidos.
* itemCount: Quantidade de itens na lista (se a lista é fixa).
* itemBuilder: Função que constrói cada item da lista dinamicamente.


***

### 7 – AppBar
O AppBar é nada menos do que o cabeçalho do aplicativo, de grande importância para a navegação do usuário no app. Ele contará com outros Widgets como IconButton citado acima e o TextField, que será explicado abaixo.

Principais parâmetros:
* title: Título da AppBar.
* leading: Widget exibido à esquerda, geralmente um ícone de volta.
* actions: Lista de widgets exibidos à direita, como botões.


***

### 8 – TextField
Esse Widget serve para entrada de texto da parte do usuário, necessário para a navegação no app e para pesquisa de praias e cidades litorâneas de São Paulo.

Principais parâmetros:
* key: Um valor único para identificar o widget na árvore de widgets.
* controller: Controla o texto exibido e permite edição.
* decoration: Define estilo visual como borda, hint (texto de sugestão).
* keyboardType: Define o tipo de teclado (numérico, texto, etc).


***

### 9 – BottonNavigationBar
Esse Widget serve para colocar uma barra de navegação no fundo da pagina, essa barra é fixa no fundo e contém os ícones para navegação entre as telas principais.

Principais parâmetros:
* items: Lista de botões (icon e label).
* currentIndex: Índice do item selecionado.
* onTap: Função chamada ao tocar em um item.
* type: Define o tipo (fixed ou shifting).
* selectedItemColor: Cor do item selecionado.
* unselectedItemColor: Cor dos itens não selecionados.
* backgroundColor: Cor de fundo da barra.
* elevation: Sombra da barra (profundidade).


