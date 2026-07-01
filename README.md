# Bangangt--tour
index.html
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bangangté Tour — Réservez & Commandez</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,600;9..144,700;9..144,900&family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --terre: #b5502e;
    --terre-dark: #8a3a1f;
    --indigo: #2c3560;
    --indigo-deep: #1a2040;
    --sable: #f2e6d3;
    --sable-light: #faf4e8;
    --ecorce: #3d2b1f;
    --or: #d9a441;
    --vert-feuille: #5c7346;
    --ligne: rgba(61,43,31,0.15);
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  html{scroll-behavior:smooth;}
  body{
    background: var(--sable-light);
    color: var(--ecorce);
    font-family: 'Space Grotesk', sans-serif;
    min-height:100vh;
    position:relative;
    overflow-x:hidden;
  }
  body::before{
    content:"";
    position:fixed; inset:0;
    background-image:
      repeating-linear-gradient(45deg, transparent, transparent 38px, rgba(181,80,46,0.035) 38px, rgba(181,80,46,0.035) 40px),
      repeating-linear-gradient(-45deg, transparent, transparent 38px, rgba(44,53,96,0.03) 38px, rgba(44,53,96,0.03) 40px);
    pointer-events:none;
    z-index:0;
  }

  /* ---------- HERO ---------- */
  header.hero{
    position:relative;
    background: linear-gradient(160deg, var(--indigo-deep) 0%, var(--indigo) 55%, var(--terre-dark) 130%);
    color: var(--sable-light);
    padding: 64px 24px 90px;
    overflow:hidden;
  }
  header.hero::after{
    content:"";
    position:absolute; left:0; right:0; bottom:-1px; height:60px;
    background: var(--sable-light);
    clip-path: polygon(0 100%, 100% 100%, 100% 40%, 92% 60%, 84% 35%, 76% 62%, 68% 30%, 60% 58%, 52% 32%, 44% 60%, 36% 34%, 28% 58%, 20% 30%, 12% 60%, 4% 35%, 0 55%);
  }
  .hero-inner{ max-width: 980px; margin: 0 auto; position:relative; z-index:2;}
  .eyebrow{
    font-size: 0.75rem; letter-spacing: 0.28em; text-transform:uppercase;
    color: var(--or); font-weight:600; margin-bottom: 18px;
    display:flex; align-items:center; gap:10px;
  }
  .eyebrow::before{content:""; width:26px; height:1px; background:var(--or); display:inline-block;}
  h1.title{
    font-family:'Fraunces', serif;
    font-weight: 900;
    font-size: clamp(2.6rem, 7vw, 5.2rem);
    line-height: 0.98;
    letter-spacing: -0.01em;
  }
  h1.title em{
    font-style: italic;
    font-weight:400;
    color: var(--or);
  }
  .hero-sub{
    max-width: 560px;
    margin-top: 22px;
    font-size: 1.05rem;
    line-height:1.6;
    color: rgba(250,244,232,0.82);
  }
  
  /* ---------- FLOATING CART BUTTON ---------- */
  .cart-toggle-btn {
    position: fixed; bottom: 24px; right: 24px; z-index: 40;
    background: var(--indigo); color: white; border: 2px solid var(--ecorce);
    padding: 14px 22px; border-radius: 999px; font-weight: bold;
    box-shadow: 4px 4px 0 var(--terre); cursor: pointer; display: flex; align-items: center; gap: 10px;
  }
  .cart-toggle-btn:hover { transform: translate(-2px, -2px); box-shadow: 6px 6px 0 var(--terre); }
  .cart-badge { background: var(--or); color: var(--ecorce); border-radius: 50%; padding: 2px 8px; font-size: 0.8rem; }

  /* ---------- CONTROLS ---------- */
  .controls-wrap{
    max-width: 980px; margin: -46px auto 0; padding: 0 24px;
    position:relative; z-index: 5;
  }
  .controls{
    background: var(--sable-light);
    border: 1.5px solid var(--ecorce);
    border-radius: 4px;
    padding: 22px 22px 18px;
    box-shadow: 6px 6px 0 var(--terre);
  }
  .controls-row{
    display:flex; gap:10px; flex-wrap:wrap; align-items:center; justify-content:space-between;
  }
  .toggle-group{ display:flex; gap:8px; }
  .toggle-btn{
    font-family:'Space Grotesk',sans-serif;
    font-weight:600; font-size:0.85rem;
    padding: 10px 18px;
    border: 1.5px solid var(--ecorce);
    background: transparent;
    color: var(--ecorce);
    border-radius: 999px;
    cursor:pointer;
    transition: all 0.18s ease;
  }
  .toggle-btn.active{
    background: var(--terre);
    border-color: var(--terre);
    color: var(--sable-light);
  }
  .toggle-btn:hover:not(.active){ background: rgba(181,80,46,0.08); }

  .search-box{
    flex:1; min-width:180px; max-width:280px;
    display:flex; align-items:center; gap:8px;
    border-bottom: 1.5px solid var(--ecorce);
    padding: 8px 2px;
  }
  .search-box input{
    border:none; outline:none; background:transparent;
    font-family:'Space Grotesk',sans-serif; font-size:0.92rem; color:var(--ecorce);
    width:100%;
  }

  .sort-select{
    font-family:'Space Grotesk',sans-serif; font-weight:600; font-size:0.85rem;
    padding: 9px 14px;
    border: 1.5px solid var(--ecorce);
    background: var(--sable-light);
    color: var(--ecorce);
    border-radius: 999px;
    cursor:pointer;
  }

  .count-line{
    margin-top:14px; font-size:0.82rem; color: rgba(61,43,31,0.65);
    font-style: italic; font-family:'Fraunces', serif;
  }

  /* ---------- MAIN LAYOUT ---------- */
  main{
    max-width: 980px; margin: 0 auto; padding: 46px 24px 100px;
    position:relative; z-index:1;
  }

  .grid{
    display:grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 24px;
  }

  .card{
    background: var(--sable-light);
    border: 1.5px solid var(--ecorce);
    border-radius: 3px;
    padding: 20px;
    position:relative;
    cursor:pointer;
    transition: transform 0.16s ease, box-shadow 0.16s ease;
    display:flex; flex-direction:column; gap:10px;
    min-height: 240px;
  }
  .card:hover{
    transform: translate(-3px,-3px);
    box-shadow: 5px 5px 0 var(--terre);
  }
  .card.resto:hover{ box-shadow: 5px 5px 0 var(--indigo); }

  .card-top{ display:flex; justify-content:space-between; align-items:flex-start; gap:10px; }
  .kind-tag{
    font-size:0.65rem; text-transform:uppercase; letter-spacing:0.12em; font-weight:700;
    padding: 4px 9px; border-radius:999px;
    white-space:nowrap;
  }
  .kind-tag.hotel{ background: rgba(181,80,46,0.14); color: var(--terre-dark); }
  .kind-tag.resto{ background: rgba(44,53,96,0.12); color: var(--indigo); }

  .card h3{
    font-family:'Fraunces', serif; font-weight:700; font-size:1.28rem; line-height:1.15;
  }
  .card .addr{
    font-size: 0.8rem; color: rgba(61,43,31,0.6); line-height:1.4;
  }
  .price-tag {
    font-weight: bold; color: var(--terre); font-size: 0.95rem; margin-top: 4px;
  }
  .card.resto .price-tag { color: var(--indigo); }
  .stars{ font-size:0.95rem; color: var(--or); letter-spacing:1px; }
  .rating-num{ font-size:0.78rem; color: rgba(61,43,31,0.55); font-weight:600; margin-left:4px;}

  .card-note{
    margin-top:auto;
    font-size: 0.82rem;
    color: var(--ecorce);
    line-height:1.5;
    padding-top:8px;
    border-top: 1px dashed var(--ligne);
  }

  .card-footer{
    display:flex; justify-content:space-between; align-items:center;
    font-size:0.75rem; font-weight: bold;
  }
  .card.hotel .card-footer { color: var(--terre); }
  .card.resto .card-footer { color: var(--indigo); }

  /* ---------- MODALS & PANELS ---------- */
  .modal-overlay{
    position:fixed; inset:0; background: rgba(26,32,64,0.55);
    display:none; align-items:center; justify-content:center; z-index:50;
    padding: 20px; backdrop-filter: blur(2px);
  }
  .modal-overlay.open{ display:flex; }
  .modal{
    background: var(--sable-light);
    border: 2px solid var(--ecorce);
    border-radius: 4px;
    max-width: 520px; width:100%;
    max-height: 85vh; overflow-y:auto;
    padding: 30px;
    box-shadow: 10px 10px 0 var(--terre);
    position:relative;
  }
  .modal.resto{ box-shadow: 10px 10px 0 var(--indigo); }
  .modal-close{
    position:absolute; top:16px; right:16px;
    width:32px; height:32px; border-radius:50%;
    border: 1.5px solid var(--ecorce); background:transparent;
    font-size:1rem; cursor:pointer; display:flex; align-items:center; justify-content:center;
  }
  .modal-close:hover{ background: var(--ecorce); color: var(--sable-light); }
  
  /* Formulaires internes */
  .booking-form {
    margin-top: 20px; padding-top: 20px; border-top: 2px solid var(--ecorce);
  }
  .form-group { margin-bottom: 14px; }
  .form-group label { display: block; font-size: 0.8rem; font-weight: bold; margin-bottom: 4px; text-transform: uppercase; }
  .form-group input, .form-group select {
    width: 100%; padding: 10px; border: 1.5px solid var(--ecorce); background: white; font-family: inherit; border-radius: 4px;
  }
  
  .menu-item-row {
    display: flex; justify-content: space-between; align-items: center;
    padding: 10px 0; border-bottom: 1px dashed var(--ligne);
  }

  .btn-primary, .btn-secondary{
    font-family:'Space Grotesk',sans-serif; font-weight:600; font-size:0.85rem;
    padding: 11px 18px; border-radius:999px; text-decoration:none;
    display:inline-flex; align-items:center; gap:6px;
    cursor:pointer; border:1.5px solid var(--ecorce);
  }
  .btn-primary{ background: var(--ecorce); color: var(--sable-light); width: 100%; justify-content: center; margin-top: 10px;}
  .card.hotel .btn-primary { background: var(--terre); color: white; }
  .card.resto .btn-primary { background: var(--indigo); color: white; }
  .btn-primary:hover{ opacity: 0.9; }
  
  /* Panier / Résumé */
  .cart-item { padding: 12px 0; border-bottom: 1px solid var(--ecorce); }
  .cart-total { font-size: 1.2rem; font-weight: bold; margin-top: 20px; text-align: right; }

  footer{
    text-align:center; padding: 30px 20px 50px;
    font-size:0.78rem; color: rgba(61,43,31,0.45);
    font-family:'Fraunces', serif; font-style:italic;
  }

  @media (max-width:600px){
    .controls-row{ flex-direction:column; align-items:stretch; }
    .search-box{ max-width:none; }
  }
</style>
</head>
<body>

<header class="hero">
  <div class="hero-inner">
    <div class="eyebrow">Bangangté Tour · Réservations & Commandes</div>
    <h1 class="title">Bangangté,<br><em>en un clic.</em></h1>
    <p class="hero-sub">Planifiez votre séjour dans le Ndé. Réservez vos chambres d'hôtel de charme et commandez les meilleures spécialités bamiléké directement auprès des restaurateurs locaux.</p>
  </div>
</header>

<div class="controls-wrap">
  <div class="controls">
    <div class="controls-row">
      <div class="toggle-group" id="filterGroup">
        <button class="toggle-btn active" data-filter="all">Tout voir</button>
        <button class="toggle-btn" data-filter="hotel">Hôtels</button>
        <button class="toggle-btn" data-filter="resto">Restaurants (Menus)</button>
      </div>
      <div class="search-box">
        <span>⌕</span>
        <input type="text" id="searchInput" placeholder="Hôtel, plat, lieu...">
      </div>
      <select class="sort-select" id="sortSelect">
        <option value="rating">Mieux notés</option>
        <option value="az">Ordre alphabétique</option>
      </select>
    </div>
    <div class="count-line" id="countLine"></div>
  </div>
</div>

<main>
  <div id="resultsGrid" class="grid"></div>
</main>

<button class="cart-toggle-btn" id="cartToggle">
  <span>🛒 Mon Panier / Réservations</span>
  <span class="cart-badge" id="cartBadge">0</span>
</button>

<footer>Bangangté Tour — Solution de réservation locale intégrée · Département du Ndé, Cameroun</footer>

<!-- MODAL PRINCIPAL (FICHE & ACTION) -->
<div class="modal-overlay" id="modalOverlay">
  <div class="modal" id="modalContent"></div>
</div>

<!-- MODAL PANIER -->
<div class="modal-overlay" id="cartOverlay">
  <div class="modal" style="box-shadow: 10px 10px 0 var(--or);">
    <button class="modal-close" id="cartClose">✕</button>
    <h2 style="font-family:'Fraunces', serif; margin-bottom: 20px;">Votre Panier & Demandes</h2>
    <div id="cartItemsList"><!-- Injecté en JS --></div>
    <div class="cart-total" id="cartTotal">Total : 0 FCFA</div>
    <div class="booking-form" id="checkoutFormBlock" style="display:none;">
      <div class="form-group">
        <label>Votre Nom Complet</label>
        <input type="text" id="clientName" required placeholder="Ex: Jean Kamga">
      </div>
      <div class="form-group">
        <label>Numéro de Téléphone (WhatsApp de préférence)</label>
        <input type="tel" id="clientPhone" required placeholder="Ex: 6xx xx xx xx">
      </div>
      <button class="btn-primary" style="background: var(--vert-feuille); color:white;" onclick="validateCheckout()">Confirmer et Finaliser la commande</button>
    </div>
  </div>
</div>

<script>
// Base de données enrichie avec tarifs et menus
const PLACES = [
  {
    kind: "hotel", name: "Farhyda & Frères Hôtels",
    addr: "Bangangté, Cameroun", rating: 3.9, reviews: 70, basePrice: 25000,
    note: "Bâtiment propre, personnel accueillant, cuisine locale appréciée.",
    rooms: [{type:"Classique", price:25000}, {type:"VIP", price:45000}]
  },
  {
    kind: "hotel", name: "Gallaghers city (YameHome)",
    addr: "Bangangte, Cameroun", rating: 4.6, reviews: 9, basePrice: 30000,
    note: "Maison d'hotes très bien notée pour son calme et sa propreté impeccable.",
    rooms: [{type:"Standard Confort", price:30000}, {type:"Suite Privée", price:60000}]
  },
  {
    kind: "hotel", name: "Penko Hôtel Touristique",
    addr: "Quartier Babiansseu, Bangangte", rating: 3.3, reviews: 41, basePrice: 15000,
    note: "Situé à l'entrée de la ville, bungalows spacieux traditionnels.",
    rooms: [{type:"Bungalow Simple", price:15000}, {type:"Bungalow Familial", price:30000}]
  },
  {
    kind: "resto", name: "Le Keurtis",
    addr: "Face Tribune, Bangangté", rating: 3.7, reviews: 58,
    note: "Restaurant/pizzeria propre et familial. Unique dans la région.",
    menu: [{item: "Pizza Royale du Ndé", price: 5500}, {item: "Pizza Margherita", price: 4000}, {item: "Frites / Poulet", price: 3500}]
  },
  {
    kind: "resto", name: "Chez Eugénie (Restaurant)",
    addr: "Bangangte, Cameroun", rating: 3.4, reviews: 198,
    note: "Adresse mythique pour son poisson grillé et sa bonne ambiance en soirée.",
    menu: [{item: "Grand Bar de l'Ouest grillé", price: 6000}, {item: "Koki traditionnel", price: 2500}, {item: "Bâton de manioc (l'unité)", price: 300}]
  },
  {
    kind: "resto", name: "Mood Restaurant Cave",
    addr: "Bangangté, Cameroun", rating: 3.8, reviews: 31,
    note: "Concept moderne et abordable, très prisé par la jeunesse estudiantine.",
    menu: [{item: "Burger local Ouest", price: 2000}, {item: "Chawarma Poulet", price: 1500}, {item: "Jus frais pressé", price: 1000}]
  }
];

let cart = [];
let currentFilter = "all";
let currentSort = "rating";
let currentSearch = "";

function starString(rating){
  if(!rating) return "☆☆☆☆☆";
  const full = Math.round(rating);
  return "★".repeat(full) + "☆".repeat(5-full);
}

function render(){
  const grid = document.getElementById('resultsGrid');
  let items = PLACES.filter(p => currentFilter === "all" || p.kind === currentFilter);
  
  if(currentSearch.trim() !== ""){
    const q = currentSearch.trim().toLowerCase();
    items = items.filter(p => p.name.toLowerCase().includes(q) || p.note.toLowerCase().includes(q));
  }
  
  items.sort((a,b)=>{
    if(currentSort === "rating") return (b.rating ?? -1) - (a.rating ?? -1);
    if(currentSort === "az") return a.name.localeCompare(b.name);
    return 0;
  });

  document.getElementById('countLine').textContent = `${items.length} options prêtes pour réservation immédiate.`;

  grid.innerHTML = items.map(p => {
    const realIdx = PLACES.indexOf(p);
    const stars = starString(p.rating);
    const pricingText = p.kind === 'hotel' ? `Dès ${p.basePrice} FCFA / nuit` : `Plats à la carte`;
    
    return `
    <div class="card ${p.kind}" onclick="openModal(${realIdx})">
      <div class="card-top">
        <h3>${p.name}</h3>
        <span class="kind-tag ${p.kind}">${p.kind === 'hotel' ? 'Chambres' : 'Restaurant'}</span>
      </div>
      <div class="addr">${p.addr}</div>
      <div><span class="stars">${stars}</span><span class="rating-num">${p.rating || 'N/A'}</span></div>
      <div class="price-tag">${pricingText}</div>
      <div class="card-note">${p.note}</div>
      <div class="card-footer">
        <span>${p.kind === 'hotel' ? 'Réserver une chambre ➔' : 'Commander un plat ➔'}</span>
      </div>
    </div>`;
  }).join('');
}

function openModal(idx){
  const p = PLACES[idx];
  const modal = document.getElementById('modalContent');
  modal.className = 'modal ' + p.kind;
  
  let actionHTML = '';
  
  if(p.kind === 'hotel') {
    actionHTML = `
      <div class="booking-form">
        <h4>Simuler & Réserver une formule</h4>
        <div class="form-group">
          <label>Type de Chambre</label>
          <select id="roomType" onchange="updateBookingPrice(${idx})">
            ${p.rooms.map(r => `<option value="${r.price}">${r.type} — ${r.price} FCFA/nuit</option>`).join('')}
          </select>
        </div>
        <div class="form-group">
          <label>Nombre de nuits</label>
          <input type="number" id="bookingNights" value="1" min="1" oninput="updateBookingPrice(${idx})">
        </div>
        <div style="font-weight:bold; margin: 10px 0;" id="totalBookingEstimate">Estimation : ${p.rooms[0].price} FCFA</div>
        <button class="btn-primary" onclick="addHotelToCart(${idx})">Ajouter cette nuitée au panier</button>
      </div>`;
  } else {
    actionHTML = `
      <div class="booking-form">
        <h4>Menu digital & Commande rapide</h4>
        ${p.menu.map((m, mIdx) => `
          <div class="menu-item-row">
            <div>
              <strong>${m.item}</strong><br>
              <span style="color:var(--indigo); font-size:0.85rem;">${m.price} FCFA</span>
            </div>
            <button class="toggle-btn" style="padding:4px 12px; font-size:0.75rem;" onclick="addFoodToCart(${idx}, ${mIdx})">+ Ajouter</button>
          </div>
        `).join('')}
      </div>`;
  }

  modal.innerHTML = `
    <button class="modal-close" onclick="closeModal()">✕</button>
    <h2>${p.name}</h2>
    <div class="addr">${p.addr}</div>
    <p style="font-size:0.92rem; line-height:1.6; margin-top:10px;">${p.note}</p>
    ${actionHTML}
  `;
  document.getElementById('modalOverlay').classList.add('open');
}

function closeModal(){ document.getElementById('modalOverlay').classList.remove('open'); }

function updateBookingPrice(idx) {
  const price = parseInt(document.getElementById('roomType').value);
  const nights = parseInt(document.getElementById('bookingNights').value) || 1;
  document.getElementById('totalBookingEstimate').textContent = `Estimation : ${price * nights} FCFA`;
}

function addHotelToCart(idx) {
  const p = PLACES[idx];
  const select = document.getElementById('roomType');
  const typeName = select.options[select.selectedIndex].text.split('—')[0].trim();
  const price = parseInt(select.value);
  const nights = parseInt(document.getElementById('bookingNights').value) || 1;
  
  cart.push({
    establishment: p.name,
    details: `Chambre ${typeName} (${nights} nuit(s))`,
    total: price * nights
  });
  updateCartUI();
  closeModal();
}

function addFoodToCart(idx, menuIdx) {
  const p = PLACES[idx];
  const dish = p.menu[menuIdx];
  
  cart.push({
    establishment: p.name,
    details: dish.item,
    total: dish.price
  });
  updateCartUI();
}

function updateCartUI() {
  document.getElementById('cartBadge').textContent = cart.length;
  const list = document.getElementById('cartItemsList');
  
  if(cart.length === 0) {
    list.innerHTML = `<p style="font-style:italic; color:gray;">Votre panier est vide pour le moment.</p>`;
    document.getElementById('checkoutFormBlock').style.display = 'none';
    document.getElementById('cartTotal').textContent = "0 FCFA";
    return;
  }
  
  let total = 0;
  list.innerHTML = cart.map((item, index) => {
    total += item.total;
    return `
      <div class="cart-item">
        <div style="display:flex; justify-content:space-between; align-items:flex-start;">
          <div>
            <strong>${item.establishment}</strong><br>
            <span style="font-size:0.85rem;">${item.details}</span>
          </div>
          <div style="text-align:right;">
            <span style="font-weight:bold;">${item.total} FCFA</span><br>
            <a href="#" onclick="removeItem(${index})" style="color:var(--terre); font-size:0.75rem;">Supprimer</a>
          </div>
        </div>
      </div>`;
  }).join('');
  
  document.getElementById('cartTotal').textContent = `Total Général : ${total} FCFA`;
  document.getElementById('checkoutFormBlock').style.display = 'block';
}

function removeItem(idx) {
  cart.splice(idx, 1);
  updateCartUI();
}

function validateCheckout() {
  const name = document.getElementById('clientName').value.trim();
  const phone = document.getElementById('clientPhone').value.trim();
  
  if(!name || !phone) {
    alert("Veuillez remplir votre nom et votre téléphone afin que l'établissement valide la réservation.");
    return;
  }
  
  alert(`Merci ${name} !\nVotre demande de réservation/commande a bien été transmise aux services de conciergerie de Bangangté.\nUn agent vous contactera sur le ${phone} pour confirmer.`);
  cart = [];
  updateCartUI();
  document.getElementById('cartOverlay').classList.remove('open');
}

// Evenements des boutons filtres et paniers
document.getElementById('cartToggle').addEventListener('click', () => {
  document.getElementById('cartOverlay').classList.add('open');
});
document.getElementById('cartClose').addEventListener('click', () => {
  document.getElementById('cartOverlay').classList.remove('open');
});

document.getElementById('filterGroup').addEventListener('click', (e)=>{
  const btn = e.target.closest('.toggle-btn');
  if(!btn) return;
  document.querySelectorAll('.toggle-btn').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');
  currentFilter = btn.dataset.filter;
  render();
});

document.getElementById('searchInput').addEventListener('input', (e)=>{
  currentSearch = e.target.value;
  render();
});

document.getElementById('sortSelect').addEventListener('change', (e)=>{
  currentSort = e.target.value;
  render();
});

// Initialisation
render();
updateCartUI();
</script>

</body>
</html>
