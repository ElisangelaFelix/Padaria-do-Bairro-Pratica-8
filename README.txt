Relatório do Projeto - Padaria do Bairro

Este relatório resume as oito práticas já realizadas no desenvolvimento do site da Padaria do Bairro.
O projeto tem como objetivo criar uma página web completa e funcional utilizando HTML5, CSS e JavaScript.


Prática 1 - Estrutura HTML
---------------------------------------------------
Objetivo: Construir a primeira versão do site utilizando HTML5 semântico.

Implementações realizadas:
- Criação de página inicial (index.html) com estrutura HTML5 válida.
- Inclusão de header, main e footer.
- Definição de título principal (<h1>) com nome da padaria.
- Subdivisão em seções (<h2> e <h3>) para: Sobre Nós, Produtos, Diferenciais, Localização e Horários.
- Escrita de parágrafos descritivos para apresentar a padaria.
- Criação de listas ordenadas (horários) e não-ordenadas (produtos e diferenciais).

📄 Código:
<header> <!-- contém título principal (h1), slogan, imagem da padaria e navegação -->

    <h1>Padaria do Bairro</h1> <!-- Título principal -->

    <p>Tradição e sabor desde 1985</p> <!-- Descrição -->
    </header>
 
    <main> <!-- conteúdo principal dividido em seções semânticas -->
    <section> <!-- Seção SOBRE NÓS e etc... -->
        <h2> Sobre Nós</h2>
        <h3>Nossa Historia</h3>
        <p>A Padaria do Bairro foi fundada em 1985 com o obetivo de oferecer produos frescos e de alta qualidade para a comunidade local.</p>
        <h3>Nossa Missão</h3>
        <p>Oferecer alimentos deliciosos e saudáveis, promovendo o bem-estar e a satisfação dos nossos clientes.</p>
        <h2>Nossos Produtos</h2>
        <h3>Pães Tradicionais</h3>
        <ul> <!-- subseção com descrições -->
            <li> Pão francês tradicional </li>
            <li> Pão de açúcar integral </li>
        </ul> 


PRÁTICA 2 - Tabelas, Imagens e Vídeos
---------------------------------------------------
Objetivo: Enriquecer o site com conteúdo visual e informações estruturadas.

Implementações realizadas:
- Criação de tabela de cardápio (categoria, produto, descrição e preço).
- Criação de tabela com horários detalhados de funcionamento.
- Inserção de imagens dos produtos e fachada da padaria, com atributos alt para acessibilidade.
- Inclusão de vídeo institucional via <video> (local) ou <iframe> (YouTube).
- Organização de pastas: images/, videos/.

📄 Código:
	 <table>
            <body>
             <thead>
                <tr>
                    <th>Categoria</th>
                    <th>Produto</th>
                    <th>Descrição</th>
                    <th>Preços</th>
                </tr>
                <tr>
                    <td> Pães </td>
                    <td> Pão Francês </td>
                    <td> Crocante por fora e macio por dentro </td>
                    <td> R$ 0,80 </td>
                </tr>
 	</tbody>
	</thead>
	</table>
	
        <img src="images/produto/pao-frances.png" alt="Pão Francês" width="50px" height="50px">

 	<video controls width="560">
            <source src="videos/video-institucional.mp4" type="video/mp4">
        </video>
        <h3>Nossa Historia</h3>
        <iframe src="https://tecnicofat.github.io/files/videos/padaria.mp4" title="padaria" frameborder="0" allow="accelerometer; autoplay; clipboard write; encrypted media; gyroscope; picture in picture; web share" referrerpolicy="strict origin when cross origin" 
        allowfullscreen></iframe>


PRÁTICA 3 - Desenvolvimento de Formulários
---------------------------------------------------
Objetivo: Criar formulários para interação com clientes.

Implementações realizadas:
- Formulário de Contato (Nome, Email, Telefone, Assunto, Mensagem).
- Formulário de Pedidos Especiais (produto, sabor, data, observações).
- Formulário de Feedback (avaliação, comentários).
- Formulário de Cadastro/Newsletter (dados pessoais, endereço, preferências, termos).
- Uso de validações HTML5 (required, pattern, minlength).
- Estrutura semântica com fieldset e legend para organização.
- Navegação entre páginas: contato.html, pedidos.html, feedback.html, cadastro.html.

📄 Código:
<form >
        <fieldset>
        <legend> <h3> 📝 Contato Geral</h3> </legend>
        <label for="nome">👤Nome:</label>
        <input type="text" id="nome" name="nome" required><br> <br>

        <label for="email">📧Email:</label>
        <input type="email" id="email" name="email" required><br> <br>

        <label for="telefone">📞Telefone:</label>
        <input type="tel" id="telefone" placeholder="(XX) XXXXX-XXXX " ><br> <br>
        </fieldset>

	<button type="submit">Enviar Mensagem</button>

</form>


PRÁTICA 4 - Estilização com CSS
---------------------------------------------------
Objetivo: Definir identidade visual e melhorar experiência do usuário.

Implementações realizadas:
- Criação de style.css vinculado a todas as páginas.
- Paleta de cores definida (tons terrosos, dourados ou avermelhados).
- Hierarquia tipográfica clara (h1 > h2 > h3 > p).
- Layout centralizado com container e espaçamento consistente.
- Estilização de tabelas, formulários, botões e rodapé.
- Aplicação de efeitos visuais: hover, transições suaves, foco em inputs.
- Organização do CSS com comentários e boas práticas.
- Site com identidade visual consistente, mais atrativo e responsivo.

📄 Código CSS:


body {
  font-family: Arial, sans-serif;
  line-height: 1.6;
  background-color: #dddddd;
}

header {
  background-color: #e1c542; /* Amarelo mais suave */
  padding: 20px 20px 10px; /* reduzido */
  text-align: center;
  position: relative;
  
}

header img {
  margin-top: 0;
  margin-bottom: 10px;
}
  

header h1 {
  margin-top: 0;
  font-size: 2.5rem;
  color: #000;
}



.btn-adicionar { /* Botão de adicionar */
  background-color: #ecc84f;
  border: none;
  padding: 8px 14px;
  border-radius: 5px;
  color: white;
  font-weight: bold;
  cursor: pointer;
  transition: 0.3s;
}

.btn-adicionar:hover {
  background-color: #d4ae3f;
  transform: scale(1.05); /* efeito leve de zoom */


PRÁTICA 5 - Seletores CSS e Organização do Estilo
---------------------------------------------------
Objetivo: Aprimorar o design da página aplicando corretamente os seletores CSS e organizando o estilo de forma reutilizável, visualmente atrativa e eficiente.

Implementações realizadas:
- Aplicação de seletores de elemento, classe e ID para definir estilos personalizados em diferentes partes do site.
- Uso de seletores avançados, como descendentes, filhos diretos e pseudo-classes (:hover, :first-child, :nth-child).
- Criação de classes utilitárias como .text-center, .btn-comprar, .produto-destaque para reutilização de estilo.
- Efeitos visuais com transições suaves e realce ao passar o mouse nos cards dos produtos.
- Organização do CSS em seções comentadas: Reset, Layout, Componentes, Utilitários.
- Melhoria na experiência do usuário com realce visual em botões, cards e interatividade mais moderna.

📄 Código CSS:

.produto-card{
  background: #fff;
  border: 1px solid var(--color-border);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  padding: var(--space-3);
  display: grid; gap: var(--space-2);
  transition: transform .3s ease;
  text-align: center;
  justify-items: center;
}
/* descendente: estiliza .produto-titulo apenas dentro de .produto-card */
.produto-card .produto-titulo{ color: var(--color-text); }

/* Efeito ao passar o mouse */
.produto-card:hover {
  transform: scale(1.03); 
  box-shadow: 0 6px 15px rgba(0, 0, 0, 0.2);
  background-color: #f0ed4d;
  border-color: #ecc84f;
}

/* Classe especial de destaque */
.produto-destaque{
  border: 2px solid var(--color-primary);
  position: relative;
}
.produto-destaque::after{
  content: "Destaque";
  position: absolute;
  top: 10px; right: 10px;
  background: var(--color-primary);
  color: #fff;
  padding: .2rem .5rem;
  border-radius: 999px;
  font-size: .75rem;
}

/* Cartões alternados usando :nth-child (padrões) */
#produtos .produto-card:nth-child(odd){ /* ímpares */
  border-style: solid;
}
#produtos .produto-card:nth-child(even){ /* pares */
  border-style: dashed;
}


PRÁTICA 6 - Posicionamento, Camadas e Responsividade
---------------------------------------------------
Objetivo: Implementar técnicas de posicionamento avançado em CSS, trabalhar com camadas (z-index) e aplicar recursos de responsividade.

Implementações realizadas:
- Criação de header fixo que permanece no topo durante a rolagem.
- Inclusão de seção hero com banner principal.
- Implementação de cards de produtos com sobreposição de texto (position: absolute).
- Uso de badges de "Promoção" e "Novo" posicionados com top/left.
- Criação de elementos fixos: botão de WhatsApp e botão "Voltar ao topo".
- Implementação de menu dropdown e menu lateral responsivo.
- Criação de modais de produto com overlay escuro (z-index).
- Inserção de tooltips com camadas sobre outros elementos.
- Aplicação de position: sticky em filtros de produtos.
- Ajustes de layout para diferentes tamanhos de tela (responsividade).
- Validação de acessibilidade nos elementos posicionados.

📄 Código HTML:

<!-- Header fixo -->
<header class="header">
  <div class="container header-inner">
    <img src="images/logo/padaria-do-bairro.jpeg" alt="Logo" class="logo"/>
    <a href="#" class="brand">Padaria do Bairro</a>

    <nav class="nav only-desktop">
      <a href="#hero" class="nav-link">Início</a>
      <a href="#produtos" class="nav-link">Produtos</a>
      <a href="#sobre" class="nav-link">Sobre nós</a>
    </nav>
  </div>
</header>

<!-- Card de produto com overlay e badge -->
<article class="card paes">
  <div class="card-img">
    <span class="badge green">Promoção</span>
    <img src="images/produto/pao-frances.png" alt="Pão Francês">
    <span class="card-overlay">Crocante por fora, macio por dentro.</span>
  </div>
  <div class="card-body">
    <h3>Pão Francês</h3>
    <p>Fermentação natural de 24h.</p>
  </div>
</article>

<!-- Botão fixo (flutuante) -->
<div class="btn-fixed">
  <button id="back-to-top" class="back-to-top btn-floating">
    ⬆ Voltar ao topo
  </button>
  <a href="https://www.whatsapp.com/" 
     class="btn-whatsapp btn-floating" target="_blank" rel="noopener">
    WhatsApp
  </a>
</div>

📄 Código CSS:

/* Header fixo no topo */
.header {
  position: fixed;
  top: 0; left: 0; right: 0;
  height: 80px;
  background: #ecc84f;
  box-shadow: var(--shadow);
  z-index: 1000; /* garante sobreposição sobre o conteúdo */
}

/* Overlay dentro do card */
.card-overlay {
  position: absolute;
  bottom: 0; left: 0; right: 0;
  background: rgba(160, 160, 160, 0.7);
  color: #fff;
  padding: 0.3rem;
  font-size: 0.9rem;
  text-align: center;
  opacity: 0;
  transition: opacity 0.3s ease;
}
.card-img:hover .card-overlay {
  opacity: 1;
}

/* Badge de destaque */
.badge {
  position: absolute;
  top: 10px;
  left: 10px;
  font-size: 0.7rem;
  font-weight: bold;
  padding: 0.3rem 0.6rem;
  border-radius: 999px;
  color: white;
}

/* Filtros sticky durante a rolagem */
.filters {
  position: sticky;
  top: 60px;
  background: #faf7ed;
  padding: .5rem;
  z-index: 900;
}

/* Botões fixos */
.btn-fixed {
  position: fixed;
  bottom: 20px;
  right: 20px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  z-index: 1000;
}


PRÁTICA 7 - Layouts utilizando GRID e FLEXBOX
---------------------------------------------------
Objetivo: Aprimorar o design e a responsividade do site da "Padaria do Bairro" utilizando
layouts bidimensionais (CSS Grid) e unidimensionais (Flexbox) para criar layouts mais complexos e eficientes

Implementações realizadas:
- Criação de menu responsivo com botão hambúrguer e sidebar lateral para dispositivos móveis.
- Manutenção do menu principal no desktop, ocultando-o em telas pequenas.
- Ajustes na seção hero utilizando CSS Grid, adaptando para coluna única em dispositivos móveis.
- Implementação de filtros funcionais com CSS puro (:has) para exibição dinâmica de categorias de produtos.
- Desenvolvimento de cards interativos com overlay em hover, badges de destaque e tooltips informativos.
- Seção de depoimentos estruturada com Flexbox, adaptável a diferentes larguras de tela.
- Footer com informações de contato, endereço e horários, responsivo com Flexbox.
- Aplicação de recursos de acessibilidade: uso de aria-label, semântica em header, main, section e footer, e contraste adequado de cores.
- Testes de responsividade em diferentes larguras de tela (desktop, tablet, celulares médios e pequenos).

Quando usar Grid ou Flexbox?
**Grid:** usado para layouts bidimensionais (ex.: hero, galeria de produtos)
**Flexbox:** usado para alinhamentos unidimensionais (ex.: header, depoimentos, footer)

📄 Código HTML:

<!-- Botão hambúrguer (mobile) -->
<button class="menu-toggle" aria-label="Abrir menu">☰</button>

<!-- Sidebar -->
<aside class="sidebar" id="sidebar">
  <button class="close-btn" aria-label="Fechar menu">&times;</button>
  <nav class="sidebar-nav">
    <a href="#hero">Início</a>
    <a href="#produtos">Produtos</a>
    <a href="#sobre">Sobre</a>
    <a href="#depoimentos">Depoimentos</a>
    <a href="#contato">Contato</a>
  </nav>
</aside>

<!-- Depoimentos -->
    <section id="depoimentos" class="depoimentos-header">
      <div class="container">
        <h2>O que nossos clientes dizem</h2>
        <div class="depoimentos">
          <div class="depoimento">
            <p>"O melhor pão francês da região, fresquinho toda manhã!"</p>
            <span>- João Silva</span>
          </div>
          <div class="depoimento">
            <p>"Atendimento maravilhoso e doces irresistíveis."</p>
            <span>- Maria Oliveira</span>
          </div>
          <div class="depoimento">
            <p>"Sempre que posso passo aqui para tomar um café."</p>
            <span>- Carlos Pereira</span>
          </div>
        </div>
      </div>
    </section>

📄 Código CSS:

/* Header (Flexbox) */
.header {
  position: fixed;
  top: 0;
  left: 0; right: 0;
  height: 70px;
  background: #ecc84f;
  display: flex;
  align-items: center;
  box-shadow: var(--shadow);
  z-index: 1000;
}
.header-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: min(1100px, 100%);
  margin: auto;
}

/* Hero (Grid) */
.hero {
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  gap: 2rem;
  padding: 6rem 2rem 2rem;
}
.hero-text h1 { font-size: 2rem; margin: 0; }
.hero-text p { margin: 1rem 0; }
.hero-img img { width: 100%; border-radius: 10px; }

/* Produtos (Grid) */
.produtos {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1.5rem;
  margin-top: 2rem;
}

.produtos-header h2 {
  border-left: 4px solid var(--primary);
  padding-left: 0.5rem;
  color: #333;
  margin-bottom: 1rem;
  text-align: left;
}

.produtos-header p {
  padding-left: 0.5rem;
  margin-bottom: 1rem;
  text-align: left;
  font-size: 1rem;
}


.card {
  background: var(--surface);
  padding: 1rem;
  border-radius: 10px;
  box-shadow: var(--shadow);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  transition: transform 0.2s ease;
}
.card-img {
  text-align: center;
  margin-bottom: 1rem;
  position: relative;
}
.card-img img { max-width: 100%; height: 120px; object-fit: contain; }
.badge {
  position: absolute;
  top: 8px; left: 8px;
  font-size: 0.75rem;
  padding: 0.3rem 0.6rem;
  border-radius: 6px;
  color: #fff;
}
.badge.green { background: #2ecc71; }
.badge.red { background: #e74c3c; }


PRÁTICA 8 - Trabalhando com Responsividade
---------------------------------------------------
Objetivo: Compreender e aplicar os princípios do design responsivo, implementando media queries eficazes para diferentes dispositivos e garantindo layouts fluidos e adaptativos.

Implementações realizadas:
- Configuração da meta viewport no index.html para compatibilidade com dispositivos móveis.
- Criação de layout mobile-first com CSS base em unidades relativas (%, rem, vw, vh).
- Definição de breakpoints principais (480px, 768px, 1024px, 1200px) para adaptação em smartphones, tablets, laptops e desktops.
- Ajustes responsivos na tipografia, espaçamentos e margens.
- Adaptação da seção Hero de duas colunas (desktop) para coluna única (mobile).
- Redimensionamento automático de imagens com `max-width: 100%` e `height: auto`.
- Implementação de menu hambúrguer e sidebar responsiva para dispositivos móveis.
- Cards e depoimentos ajustados com Grid e Flexbox para se reorganizarem em telas menores.
- Formulários e botões adaptados para interação touch-friendly.
- Testes realizados em diferentes tamanhos de tela e orientações (portrait/landscape) utilizando DevTools.

📄 Código CSS:
<meta name="viewport" content="width=device-width, initial-scale=1.0">

@media (max-width: 768px) {
  .hero { grid-template-columns: 1fr; text-align: center; }
  .hero-img { order: -1; }
}

@media (max-width: 480px) {
  .sidebar { width: 60%; max-width: 220px; }
  .brand { font-size: 0.95rem; text-align: center; }
}




CONCLUSÃO
---------------------------------------------------
Até o momento, o projeto evoluiu de uma simples estrutura HTML para um site funcional, interativo e totalmente responsivo, 
com navegação estruturada, formulários, tabelas, imagens, vídeos, design consistente e técnicas modernas de CSS.

As oito práticas foram concluídas com sucesso, e cada prática adicionou novos elementos técnicos:
- Estrutura semântica com HTML.
- Conteúdo visual e multimídia (imagens, vídeos, tabelas).
- Interatividade com formulários.
- Estilização completa com CSS e identidade visual definida.
- Aplicação de seletores avançados e organização de estilos.
- Uso de técnicas de posicionamento, camadas (z-index), elementos fixos/flutuantes, sobreposições e responsividade.
- Implementação de layouts avançados com CSS Grid e Flexbox, combinando técnicas bidimensionais e unidimensionais, garantindo alinhamentos precisos.
- Adoção do design responsivo (mobile-first), uso de media queries, imagens otimizadas e adaptação fluida para diferentes dispositivos.


Com essas implementações, o site está mais estruturado, atrativo, acessível, preparado para diferentes tamanhos de tela e pronto para evoluir para etapas futuras
como integração com backend, otimização de performance e recursos dinâmicos mais avançados.


Desenvolvido por Elisangela Felix