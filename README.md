# Página de Viagem - HTML e CSS

Este projeto foi desenvolvido para praticar HTML e CSS, criando uma página de viagem com imagens, listas e parágrafos estilizados.

## 🎨 Funcionalidades
- Estrutura básica de um documento HTML.
- Uso de CSS para estilizar títulos, textos, listas e imagens.
- Inserção de imagens ilustrativas de destinos exóticos.
- Listas de pontos turísticos e experiências imperdíveis.

## 🧩 Exemplo de código
```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8">
        <title>Projeto: Página de Viagem</title>
        <style>
            body {
            font-family: Arial, sans-serif;
            background-color: #f0f8ff;
            margin: 20px;
              }
              h1 {
              color: darkblue;
              text-align: center;
               }
               h2 {
               color: darkgreen;
               }
               p {
               font-size: 16px;
               line-height: 1.5;
               }
               ul {
               list-style-type: square;
               margin-left: 20px;
               }
               img {
               border: 3px solid #ccc;
               margin: 10px 0;
               width: 300px;
               height: auto;
               }
        </style>
    </head>
    <body>
    
        <h1>Viaje para Bali...</h1>
        <p>Bali é um destino exótico na Indonésia, famoso por suas praias paradisíacas, templos e cultura vibrante.</p>
        <img src="https://cdn.kastatic.org/third_party/javascript-khansrc/live-editor/build/images/landscapes/beach.png" alt="Praia em Bali">
        <h2>O que você vai ver</h2>
        <ul>
            <li>Templos de antigos como Tanah Lot</li>
            <li>Praias de areias brancas</li>
            <li>Campos de arroz verdejantes</li>
            <li>Mercados Locais cheios de artesanatos</li>
        </ul>
        <img src="https://upload.wikimedia.org/wikipedia/commons/6/6e/Tanah_Lot_Bali.jpg" alt="Templo Tanah Lot">
        
        <h2>Experiências imperdíveis</h2>
        <p>Você pode assistir a um espetáculo de dança tradicional, experimentar a culinária local com pratos como Nasi Goreng e explorar trilhas naturais.</p>
        <img src="https://upload.wikimedia.org/wikipedia/commons/7/7e/Nasi_Goreng.jpg" alt="Prato Típico Nasi Goreng">
        
    </body>
</html>
