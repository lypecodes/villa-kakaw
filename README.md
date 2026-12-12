# 🍪 Villa Kakaw — Torta de Cookie & Empadão Artesanal

Catálogo digital e página de pedidos desenvolvida para a **Villa Kakaw**, apresentando o cardápio de tortas de cookie, empadões artesanais, bebidas, adicionais e combos promocionais, além de horários de atendimento e formulário de encomendas.

> *"Crocante por fora, cremosa por dentro! Qualidade, sabor e muito amor em cada pedaço."*

---

## 📋 Sobre o Projeto

A aplicação funciona como uma vitrine web responsiva e intuitiva para divulgação de produtos artesanais e captação de pedidos. O layout foi projetado com foco em legibilidade, identidade visual acolhedora e navegação rápida por seções (`#inicio`, `#categorias`, `#cardapio`, `#combos`, `#sobre` e `#encomendas`).

### ✨ Funcionalidades e Seções

- **Cabeçalho Fixo (`sticky`):** navegação direta entre todas as seções da página com feedback visual ao interagir.
- **Hero Banner:** destaque principal com slogan, resumo dos produtos, pílulas de preços rápidos e botões de ação.
- **Explore por Categoria:** cartões informativos organizados em grade para acesso rápido às linhas de produtos.
- **Cardápio Principal:** exibição individual dos itens com selos de destaque, descrição, preço e botão de pedido:
  - Fatia Torta de Cookie — **R$ 13,50**
  - Fatia de Empadão — **R$ 15,50**
  - Coca-Cola 200 ml — **R$ 3,50**
  - Adicional Bola de Sorvete Oggi Creme — **R$ 3,00**
- **Combos Especiais:** comparação de preço original e promocional para combos doces, salgados e completos (a partir de **R$ 15,00**).
- **Sobre a Villa Kakaw:** apresentação dos diferenciais da produção artesanal, horários de atendimento (Segunda a Sexta das 15h às 18h e intervalo noturno do IFTM) e formas de pagamento.
- **Formulário de Pedido:** campos estruturados para nome, WhatsApp, horário/local de entrega, seleção de produto ou combo, quantidade, forma de pagamento e observações.
- **Responsividade Completa:** adaptação fluida para desktop, tablets (`<= 1140px`) e dispositivos móveis (`<= 720px`).

---

## 🛠️ Tecnologias Utilizadas

- **HTML5 Semântico:** estruturação com `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<figure>` e `<footer>`, além de atributos de acessibilidade (`aria-label`, `aria-labelledby`, `aria-hidden`).
- **CSS3 Moderno:**
  - Custom Properties (`:root`) para padronização de cores, tipografia, bordas, sombras e transições.
  - **CSS Grid** e **Flexbox** para alinhamento de grades de produtos, banners e formulários.
  - Media Queries para layout responsivo.
- **Google Fonts:** `DM Sans` (textos e interface) e `Pacifico` (títulos e logotipo).
- **Font Awesome 6.5:** iconografia vetorial.

---

## 📁 Estrutura de Pastas

```text
villa-kakaw/
├── index.html          # Estrutura principal da página
├── css/
│   └── style.css       # Folha de estilos, variáveis e responsividade
└── img/                # Imagens dos produtos, combos e banner
