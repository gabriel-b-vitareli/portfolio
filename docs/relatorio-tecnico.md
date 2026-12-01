# Relatório Técnico – Portfólio Pessoal Web

## Identificação
- **Projeto:** Portfólio Pessoal Web (Projeto Integrador Final)
- **Estudante:** Gabriel Braga Vitareli
- **Curso:** Desenvolvimento de Sistemas – Unidade Curricular LIMA

## Objetivo e público
Apresentar meus projetos, habilidades e interesses de forma clara e visual, para recrutadores, empresas, professores e colegas.

## Tecnologias
HTML e CSS. O único JavaScript é o `window.print()` do botão de impressão.

## Recursos aplicados e onde estão (arquivo `css/style.css`)

| Recurso | Onde foi usado |
|---|---|
| Seletores | Elemento (`body`, `section`), classe (`.card`), ID (`#inicio`), agrupado (`h1, h2, h3`), avançados (`section > h2`, `.card:nth-child(odd):hover`, `a[href^="http"]::after`, `.link:not(:hover)`) |
| Cores | Hex (`#ff6a1a`), `rgb()` (texto do menu no hover), `rgba()` (menu, cards, textos), `currentColor` (borda das tags e do botão de vidro) |
| Gradientes | Fundo da página, hero, botão principal, bolinha do hero e rodapé |
| CSS Columns | Seção "Sobre mim" (`column-count: 2` e `column-gap: 48px`) |
| Transformações 2D | `scale()` nos cards de tecnologia e botões, `rotate()` nos cards de projeto, `translate()` no menu, botões e cards de interesses |
| Transition | Menu, botões, cards de tecnologia, projetos e interesses |
| Animation | `@keyframes entrar` (texto do hero) e `@keyframes flutuar` (bolinha do hero) |
| Border Image | Botão "Imprimir / Salvar PDF" e card em destaque (Star Wars Strategy) |
| Múltiplos backgrounds | Hero, com 3 camadas (gradiente, estrelas em SVG, fundo escuro) |
| Fontes personalizadas | `@font-face` com a fonte Inter, na pasta `fonts/` |
| Impressão | `@page` (A4, margem 15mm) e `@media print` (esconde menu e botões, fundo branco, mostra endereço dos links) |

## Links
- GitHub: https://github.com/SEU-USUARIO
- LinkedIn: https://www.linkedin.com/in/SEU-USUARIO
- Projetos: Star Wars Strategy, Gameshelf, CRUD de Jogos e Análise NovaMart (links nos cards do portfólio)

## Justificativa visual
Mantive um visual escuro com laranja como cor de destaque, que combina com o tema tecnológico. Cards translúcidos e menu "de vidro" deixam a página leve, e a fonte Inter garante boa leitura. As seções ocupam a tela inteira para facilitar a navegação, e o menu fixo permite ir a qualquer parte rapidamente.
