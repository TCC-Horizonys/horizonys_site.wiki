# Descrição do HTML
<img width="1446" height="726" alt="image" src="https://github.com/user-attachments/assets/2b13ff50-22f4-438b-aadd-0fc4aca898ff" />
<br>
<br>
O código importa o arquivo de estilos e fontes do Google, define o idioma e configura o documento HTML.
Depois cria o header com um menu de navegação contendo links para outras partes da página e exibe a logo da empresa.

Em seguida, cria a seção hero, que é a primeira parte do site, com um título grande e um texto de apresentação da agência.
<br>
<br>
<br>
<br>
<img width="731" height="791" alt="image" src="https://github.com/user-attachments/assets/9ca4c6d3-a7ce-4f93-a112-77c22e4c01ec" />
<br>
<br>
Esse código define a seção de portfólio e estrutura um carrossel manual composto por dois slides.
Cada slide é um container (div.portfolio-item) que agrupa texto + controles + imagem.

Slide “Kalahari”
– Título e subtítulo do projeto.
– Controles de navegação (prev-btn e next-btn) responsáveis por acionar a troca de slide via JavaScript.
– Imagem slide1.png posicionada ao lado do conteúdo textual.

Slide “Crown Movies”
– Mesmo layout estrutural do primeiro slide.
– Título e subtítulo referentes ao projeto Crown Movies.
– Os mesmos botões de navegação.
– Imagem slide2.png.

No geral, o código fornece apenas a estrutura HTML do carrossel; o comportamento de transição, animação e visibilidade dos slides depende do CSS (para layout/estilo) e do JavaScript (para alternar entre os slides).
<br>
<br>
<br>
<img width="1117" height="781" alt="image" src="https://github.com/user-attachments/assets/42ca3211-77b9-47b3-b065-84ed5e847268" />
<br>
<br>
Esse código implementa a seção SOBRE NÓS + EQUIPE do site.
Ele organiza o conteúdo em duas colunas: uma com o texto institucional da empresa e outra com o grid dos membros da equipe.

A primeira coluna contém o texto descritivo da Horyzonys, explicando missão, valores e diferenciais técnicos.

A segunda coluna monta o team grid, onde cada membro é representado por um bloco (team-member) que inclui:

um container de imagem circular (member-image-placeholder yellow-circle)

a foto do integrante (img/eric.jpeg, img/gabi.jpeg, img/maria.jpeg, img/jhennifer.jpeg, img/larissa.jpeg)

o nome renderizado logo abaixo

Os últimos dois membros usam a classe adicional bottom-row no layout responsivo.
<br>
<br>
![11a164ed-8a40-49a7-a047-1bc6f6f8ced7](https://github.com/user-attachments/assets/2f99bcf9-8159-42c0-b1cd-87bdd9e1a48d)
<br>
<br>
Esse código define a seção de reviews do site, estruturando três cards de depoimentos. Cada review-card contém:

Um ícone de citação (quote-icon) usado como elemento visual.

O texto do depoimento (review-text), descrevendo a experiência do cliente com a empresa.

O nome do cliente (reviewer-name), apresentado logo abaixo do texto.

A marcação organiza todos os depoimentos dentro de um grid (reviews-grid), deixando o layout pronto para estilização via CSS (como alinhamento, espaçamento e responsividade). Não inclui JS — é apenas a estrutura sem interatividade, ideal para um layout fixo de testemunhos.

<br>
Este trecho de código estrutura a seção de contato do site, organizando os elementos em duas partes principais: o mapa e as informações de contato. O iframe incorpora o mapa do Google diretamente na página, servindo como referência visual da localização física da empresa.

Ao lado do mapa, há um card contendo três blocos de informação, cada um composto por um ícone ilustrativo e um texto correspondente: endereço, telefone e e-mail. A marcação distribui esses itens em uma grade simples (contact-grid), facilitando a aplicação de estilos de espaçamento, alinhamento e responsividade via CSS. Não há comportamento dinâmico — trata-se apenas da estrutura estática que exibe os dados de contato de forma clara e organizada.
<br>
<br>

![9c180cca-7a10-45fa-832d-6d53fbf1e60c](https://github.com/user-attachments/assets/b92c1a96-3fce-491a-bf7d-d56dc1c8d40b)

Este trecho define a estrutura do rodapé do site, organizado em três partes principais. A primeira reúne links institucionais, como Termos de Serviço, Política de Privacidade e acesso à seção “Sobre Horizonys”. Esses elementos são apresentados em texto simples e servem como navegação secundária.

A segunda parte concentra os ícones de redes sociais, cada um envolvido por uma tag de link que direciona o usuário para os perfis oficiais da empresa. Os ícones são exibidos dentro de contêineres padronizados (footer-icon-placeholder yellow-box small-box), garantindo consistência visual e facilitando a aplicação de estilos no CSS.
<br>Por fim, o rodapé inclui o espaço reservado para o logotipo (logo-placeholder footer-logo), exibindo a marca da Horizonys e finalizando a identidade visual da página. Toda a marcação mantém a organização semântica do footer e fornece uma base sólida para estilização, responsividade e expansão futura.
<br>
<br>
![e0e6d10d-e0ab-4624-8525-808608ed24c7](https://github.com/user-attachments/assets/e85ba3cf-f51a-47f5-b731-eea6f344e9c4)
<br> 
<br>
O código organiza um sistema completo de navegação entre slides. Ele começa identificando todos os elementos que fazem parte do carrossel e guarda qual deles está ativo no momento. A função central é responsável por trocar o slide visível: ela remove a classe que destaca o slide atual, calcula o próximo índice de forma que nunca ultrapasse os limites (permitindo que o carrossel seja circular) e aplica a classe ao novo slide.

Além disso, o código procura todos os botões de avançar e voltar presentes na página e associa a cada um deles um evento de clique. Sempre que o usuário clica em um desses botões, a função de atualização é acionada, movendo o carrossel para frente ou para trás. Dessa forma, o sistema garante uma navegação fluida, contínua e sincronizada entre os slides.