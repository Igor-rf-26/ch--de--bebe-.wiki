<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Chá de Bebê Interativo</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Fredoka+One&family=Roboto&display=swap');

  body {
    font-family: 'Roboto', sans-serif;
    background: linear-gradient(135deg, #fff0f5, #ffe4e1);
    color: #333;
    text-align: center;
    padding: 20px;
  }
  h1 {
    font-family: 'Fredoka One', cursive;
    color: #ff6f91;
    font-size: 2.2em;
    margin-bottom: 10px;
  }
  p {
    font-size: 1.1em;
    margin-bottom: 20px;
  }
  select {
    padding: 10px;
    border-radius: 10px;
    border: 2px solid #ffb6c1;
    font-size: 1em;
    margin-bottom: 20px;
  }
  .item-list {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px;
    margin-top: 20px;
  }
  .item {
    background: #fff0f5;
    padding: 15px;
    border-radius: 20px;
    width: 180px;
    box-shadow: 0 6px 15px rgba(0,0,0,0.1);
    transition: transform 0.2s, box-shadow 0.2s;
    position: relative;
  }
  .item:hover {
    transform: scale(1.05);
    box-shadow: 0 10px 20px rgba(0,0,0,0.2);
  }
  .item img {
    width: 100%;
    border-radius: 15px;
    margin-bottom: 10px;
  }
  .item button {
    margin-top: 10px;
    padding: 10px 15px;
    border: none;
    border-radius: 12px;
    background: #ff6f91;
    color: white;
    cursor: pointer;
    font-weight: bold;
    font-size: 0.95em;
    transition: background 0.2s;
  }
  .item button:hover:not(:disabled) {
    background: #ff4f75;
  }
  .item button:disabled {
    background: #ccc;
    cursor: not-allowed;
  }
  .item small {
    display: block;
    margin-top: 8px;
    font-size: 0.85em;
    color: #555;
  }
</style>
</head>
<body>

<h1>🎀 Chá de Bebê da [Nome do Bebê] 🎀</h1>
<p>Escolha seu nome e o item que você vai trazer!</p>

<select id="guestSelect">
  <option value="">-- Selecione seu nome --</option>
</select>

<div class="item-list" id="itemList"></div>

<script>
// Lista de convidados
const guests = [
  'Mãe','Gi','Deise','Nani','Bárbara','Dona Antonia','Vó Célia','Vó Quinha',
  'Sogra','Carol','Ariadne','Paty','Vanessa','Tia Neia','Tia Adriane','Aline',
  'Bruna','Tia Elis','Kiane','Eliane','Tia Tere','Tia Preta','Jessica','Tia Elaine',
  'Jorce','Elaine','Bianca','Brandina','Tainara','Milene','Bianca','Dhiule',
  'Duda','Dona Verilda','Gabriela','Vitória','Bruna','Sonara','Taynara'
];

// Preencher dropdown com nomes
const guestSelect = document.getElementById('guestSelect');
guests.forEach(name => {
  const option = document.createElement('option');
  option.value = name;
  option.textContent = name;
  guestSelect.appendChild(option);
});

// Lista de itens do chá
const items = [
  { id: 1, name: 'Fralda 🍼', img: 'https://via.placeholder.com/150/FFB6C1/fff?text=Fralda' },
  { id: 2, name: 'Body de Bebê 👶', img: 'https://via.placeholder.com/150/FFC0CB/fff?text=Body' },
  { id: 3, name: 'Brinquedo 🧸', img: 'https://via.placeholder.com/150/FFB6C1/fff?text=Brinquedo' },
  { id: 4, name: 'Chupeta 🍼', img: 'https://via.placeholder.com/150/FFC0CB/fff?text=Chupeta' },
  { id: 5, name: 'Manta 🌸', img: 'https://via.placeholder.com/150/FFB6C1/fff?text=Manta' }
];

// Carregar escolhas salvas do localStorage
let chosenItems = JSON.parse(localStorage.getItem('chosenItems')) || {};

// Função para renderizar os itens
function renderItems() {
  const itemList = document.getElementById('itemList');
  itemList.innerHTML = '';
  items.forEach(item => {
    const chosenBy = chosenItems[item.id];
    const isChosen = !!chosenBy;
    const itemDiv = document.createElement('div');
    itemDiv.classList.add('item');
    itemDiv.innerHTML = `
      <img src="${item.img}" alt="${item.name}">
      <h3>${item.name}</h3>
      <button ${isChosen ? 'disabled' : ''} onclick="chooseItem(${item.id})">
        ${isChosen ? 'Escolhido' : 'Escolher'}
      </button>
      ${isChosen ? <small>Escolhido por: ${chosenBy}</small> : ''}
    `;
    itemList.appendChi