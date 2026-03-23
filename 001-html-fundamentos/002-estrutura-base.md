Tópico 2: Estrutura base (<!DOCTYPE>, <html>, <head>, <body>)
A estrutura base é o “contrato mínimo” entre seu arquivo e o navegador.  
Sem isso, o browser até tenta renderizar, mas você perde previsibilidade.

<!DOCTYPE html> ativa o modo padrão do HTML5.
<html> envolve tudo e define o idioma da página.  
<head> guarda metadados (não visuais), enquanto <body> é tudo que o usuário vê/interage.
Pensa no <head> como bastidores de um teatro (configuração), e <body> como o palco (conteúdo).
<!DOCTYPE html>
<html lang="pt-BR">
  <head>
    <!-- Codificação de caracteres -->
    <meta charset="UTF-8" />
    <!-- Ajuste de viewport para mobile -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <!-- Título exibido na aba -->
    <title>Estrutura Base HTML</title>
  </head>
  <body>
    <!-- Conteúdo visível -->
    <h1>Estrutura correta</h1>
    <p>Essa página segue a base recomendada.</p>
  </body>
</html>
Exercício 2 (obrigatório para avançar):  
Crie um arquivo HTML com essa estrutura base e adicione no <body>:
1. Um <h1> com “Página de Estudos”
2. Um <p> com “Aprendendo estrutura HTML”
3. Um <hr>
4. Outro <p> com “Próximo passo: semântica”
