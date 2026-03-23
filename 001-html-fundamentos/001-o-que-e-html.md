Tópico 1: O que é HTML e como o browser interpreta
HTML é a linguagem que define a estrutura da página (o “esqueleto”).  
O navegador lê o arquivo HTML de cima para baixo e transforma esse texto em uma árvore chamada DOM (Document Object Model).
Pensa assim:  
- HTML = estrutura da casa (paredes, portas, cômodos)  
- CSS = aparência (cores, decoração)  
- JavaScript = comportamento (portas automáticas, luz inteligente)
Se a estrutura HTML é ruim, o resto sofre: acessibilidade, SEO e manutenção ficam mais difíceis.  
Por isso, tags semânticas corretas desde o início são fundamentais.
<!DOCTYPE html>
<html lang="pt-BR">
  <head>
    <meta charset="UTF-8" />
    <title>Minha primeira página</title>
  </head>
  <body>
    <h1>Olá, mundo!</h1>
    <p>Este é meu primeiro HTML.</p>
  </body>
</html>
- <!DOCTYPE html> diz ao navegador para usar o padrão moderno de HTML5.  
- <html> é a raiz do documento.  
- <head> guarda metadados (título, charset, SEO etc.).  
- <body> contém o conteúdo visível.
Exercício 1 (obrigatório para avançar):  
Crie um HTML mínimo com:
1. lang="pt-BR" no <html>  
2. <meta charset="UTF-8">  
3. <title> com seu nome  
4. No <body>, um <h1> com “Meu Perfil” e um <p> com uma frase sobre você