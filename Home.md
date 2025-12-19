Welcome to the educacaodigital wiki!
# <!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Promoções Especiais</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f6f8;
      margin: 0;
      padding: 0;
    }

    header {
      background: #0d6efd;
      color: white;
      padding: 20px;
      text-align: center;
    }

    .container {
      max-width: 1000px;
      margin: auto;
      padding: 20px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 20px;
    }

    .card {
      background: white;
      border-radius: 8px;
      padding: 20px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
      text-align: center;
    }

    .card h2 {
      color: #0d6efd;
    }

    .preco-antigo {
      text-decoration: line-through;
      color: #999;
    }

    .preco-novo {
      font-size: 24px;
      color: #28a745;
      font-weight: bold;
    }

    button {
      margin-top: 15px;
      padding: 10px 20px;
      background: #0d6efd;
      border: none;
      color: white;
      border-radius: 5px;
      cursor: pointer;
      font-size: 16px;
    }

    button:hover {
      background: #084298;
    }

    footer {
      text-align: center;
      padding: 15px;
      background: #ddd;
      margin-top: 20px;
    }
  </style>
</head>

<body>

<header>
  <h1>🔥 Promoções Imperdíveis</h1>
  <p>Aproveite nossos cursos com desconto</p>
</header>

<section class="container">

  <div class="card">
    <h2>Pós-graduação em Educação</h2>
    <p class="preco-antigo">De R$ 2.000,00</p>
    <p class="preco-novo">Por R$ 999,00</p>
    <button>Quero me inscrever</button>
  </div>

  <div class="card">
    <h2>Curso de Matemática</h2>
    <p class="preco-antigo">De R$ 800,00</p>
    <p class="preco-novo">Por R$ 399,00</p>
    <button>Saiba mais</button>
  </div>

  <div class="card">
    <h2>Informática Básica</h2>
    <p class="preco-antigo">De R$ 500,00</p>
    <p class="preco-novo">Por R$ 199,00</p>
    <button>Matricular</button>
  </div>

</section>

<footer>
  © 2025 - Seu Site de Cursos
</footer>

</body>
</html>
