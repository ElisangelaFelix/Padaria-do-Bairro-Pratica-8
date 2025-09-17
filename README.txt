Relatório do Projeto - Padaria do Bairro

Este relatório resume as oito práticas já realizadas no desenvolvimento do site da Padaria do Bairro.
O projeto tem como objetivo criar uma página web completa e funcional utilizando HTML5, CSS e JavaScript.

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

✅Link com o Resultado do site:
https://elisangelafelix.github.io/Padaria-do-Bairro-Pratica-8/
