# Soccer-Sales
Welcome to Soccer Sales! Multiple team jerseys available at great prices 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Soccer Jersey Shop</title>
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: 'Roboto', sans-serif; background: #f8f9fa; color: #333; }
  header { background: #1e3d59; color: white; padding: 20px; text-align: center; }
  nav a { color: white; margin: 0 15px; text-decoration: none; font-weight: bold; }
  nav a:hover { text-decoration: underline; }
  .banner { text-align: center; padding: 80px 20px; background: url('soccer-banner.jpg') no-repeat center/cover; color: white; }
  .banner h2 { font-size: 2.5rem; margin-bottom: 10px; }
  .banner a { color: #ff6f61; font-weight: bold; text-decoration: none; }
  .products { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; padding: 40px 20px; }
  .product { background: white; padding: 20px; border-radius: 10px; box-shadow: 0 4px 12px rgba(0,0,0,0.1); text-align: center; transition: transform 0.2s; }
  .product:hover { transform: translateY(-5px); }
  .product img { max-width: 100%; border-radius: 8px; }
  .product h3 { margin: 15px 0 10px; font-size: 1.2rem; }
  .product p { margin: 5px 0 15px; font-weight: bold; color: #1e3d59; }
  select { margin-bottom: 10px; padding: 5px; border-radius: 5px; border: 1px solid #ccc; }
  .buy-btn { background: #ff6f61; color: white; padding: 10px 25px; border: none; border-radius: 5px; cursor: pointer; font-size: 1rem; transition: background 0.2s; }
  .buy-btn:hover { background: #e55a4f; }
  .cart { position: fixed; top: 20px; right: 20px; background: #ff6f61; color: white; padding: 10px 20px; border-radius: 5px; cursor: pointer; z-index: 1000; }
  .cart:hover { background: #e55a4f; }
  .instagram-feed { text-align: center; padding: 40px 20px; background: #ffffff; }
  .instagram-feed h2 { margin-bottom: 20px; font-size: 2rem; color: #1e3d59; }
  .instagram-feed iframe { border: none; width: 100%; max-width: 400px; height: 500px; }
  footer { text-align: center; padding: 20px; background: #1e3d59; color: white; }
  footer a { color: #ff6f61; text-decoration: none; }
  footer a:hover { text-decoration: underline; }
</style>
</head>
<body>

<header>
  <h1>Soccer Jersey Shop</h1>
  <nav>
    <a href="#home">Home</a>
    <a href="#shop">Shop</a>
    <a href="#instagram">Instagram</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<section class="banner" id="home">
  <h2>Official Soccer Jerseys for Every Fan</h2>
  <p>Follow us on Instagram for latest arrivals!</p>
  <a href="https://instagram.com/yourpage" target="_blank">@yourpage</a>
</section>

<div class="cart" onclick="viewCart()">Cart (<span id="cart-count">0</span>)</div>

<section class="products" id="shop">
  <!-- Products will load here dynamically -->
</section>

<section class="instagram-feed" id="instagram">
  <h2>Our Instagram Feed</h2>
  <iframe src="https://www.instagram.com/p/CqEXAMPLE/embed" allowtransparency="true"></iframe>
</section>

<footer id="contact">
  <p>Contact us: <a href="mailto:youremail@example.com">youremail@example.com</a></p>
  <p>Follow on Instagram: <a href="https://instagram.com/yourpage" target="_blank">@yourpage</a></p>
</footer>

<script>
  // Example product list
  const products = [
    { id: 1, name: "Team Jersey 1", price: 59.99, image: "jersey1.jpg", sizes: ["S","M","L","XL"] },
    { id: 2, name: "Team Jersey 2", price: 64.99, image: "jersey2.jpg", sizes: ["S","M","L","XL"] },
    { id: 3, name: "Team Jersey 3", price: 59.99, image: "jersey3.jpg", sizes: ["S","M","L","XL"] }
  ];

  let cart = [];

  const shopSection = document.getElementById("shop");

  function renderProducts() {
    products.forEach(prod => {
      const div = document.createElement("div");
      div.className = "product";
      div.innerHTML = `
        <img src="${prod.image}" alt="${prod.name}">
        <h3>${prod.name}</h3>
        <p>$${prod.price.toFixed(2)}</p>
        <select id="size-${prod.id}">
          ${prod.sizes.map(s => `<option value="${s}">${s}</option>`).join('')}
        </select><br>
        <button class="buy-btn" onclick="addToCart(${prod.id})">Add to Cart</button>
      `;
      shopSection.appendChild(div);
    });
  }

  function addToCart(id) {
    const product = products.find(p => p.id === id);
    const size = document.getElementById(`size-${id}`).value;
    cart.push({ ...product, size });
    document.getElementById("cart-count").textContent = cart.length;
    alert(`${product.name} (${size}) added to cart!`);
  }

  function viewCart() {
    if(cart.length === 0) { alert("Your cart is empty!"); return; }
    let summary = "Your Cart:\n\n";
    cart.forEach((item,i) => summary += `${i+1}. ${item.name} (${item.size}) - $${item.price.toFixed(2)}\n`);
    const total = cart.reduce((sum,item) => sum + item.price, 0);
    summary += `\nTotal: $${total.toFixed(2)}\n\nClick OK to checkout via PayPal`;
    if(confirm(summary)) {
      window.open("https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=YOURBUTTONID","_blank");
    }
  }

  renderProducts();
</script>

</body>
</html>
