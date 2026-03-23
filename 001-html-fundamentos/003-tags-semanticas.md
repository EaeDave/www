Tópico 3: Tags semânticas (header, nav, main, section, article, aside, footer)
Tags semânticas dão significado ao conteúdo, não só aparência.  
Isso ajuda:

- leitores de tela (acessibilidade),
- motores de busca (SEO),
- você mesmo no futuro (manutenção).
Exemplo: usar <div> pra tudo funciona visualmente, mas perde contexto.  
Usar <header>, <main>, <footer> deixa claro o papel de cada parte da página.
Analogia rápida:
<div> é uma caixa genérica sem etiqueta.  
Tag semântica é uma caixa com etiqueta: “menu”, “conteúdo principal”, “rodapé”.
<body>
  <header>
    <h1>Meu Portfólio</h1>
    <nav>
      <a href="#sobre">Sobre</a>
      <a href="#projetos">Projetos</a>
    </nav>
  </header>
  <main>
    <section id="sobre">
      <h2>Sobre mim</h2>
      <p>Sou desenvolvedor e gosto de construir produtos web.</p>
    </section>
    <section id="projetos">
      <h2>Projetos</h2>
      <article>
        <h3>Projeto A</h3>
        <p>Descrição curta do projeto.</p>
      </article>
    </section>
    <aside>
      <h2>Links úteis</h2>
      <p>GitHub, LinkedIn, blog etc.</p>
    </aside>
  </main>
  <footer>
    <p>© 2026 David</p>
  </footer>
</body>
Exercício 3 (obrigatório para avançar):  
Crie um HTML usando essas tags semânticas com esta estrutura:

1. <header> com título e <nav> com 2 links
2. <main> com duas <section>
3. Dentro de uma dessas sections, use um <article>
4. Inclua um <aside>
5. Finalize com <footer>
