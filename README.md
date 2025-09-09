<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Мед і Мило - магазин подарунків</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; padding: 0; background: #fffaf0; }
    header { background: #f4a261; color: white; padding: 1rem; text-align: center; }
    .container { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 1rem; padding: 1rem; }
    .card { background: white; border-radius: 10px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); padding: 1rem; text-align: center; }
    .card img { width: 100%; border-radius: 10px; }
    .card h3 { margin: 0.5rem 0; }
    .btn { background: #2a9d8f; color: white; padding: 0.5rem 1rem; border: none; border-radius: 5px; cursor: pointer; }
    .btn:hover { background: #21867a; }
    #cart { position: fixed; right: 10px; bottom: 10px; background: white; border: 2px solid #2a9d8f; padding: 1rem; border-radius: 10px; max-width: 300px; width: 90%; }
    #checkout-form { display: none; margin-top: 1rem; }
    input, textarea { width: 100%; padding: 0.5rem; margin: 0.3rem 0; border-radius: 5px; border: 1px solid #ccc; }
  </style>
</head>
<body>
  <header>
    <h1>Мед і Мило</h1>
    <p>Подарунковий магазин натуральних товарів</p>
  </header>

  <div class="container">
    <div class="card">
      <img src="https://via.placeholder.com/250x150.png?text=%D0%9C%D0%B5%D0%B4" alt="Мед">
      <h3>Баночка меду</h3>
      <p>120 грн</p>
      <button class="btn" onclick="addToCart('Баночка меду', 120)">В кошик</button>
    </div>
    <div class="card">
      <img src="https://via.placeholder.com/250x150.png?text=%D0%9C%D0%B8%D0%BB%D0%BE" alt="Мило">
      <h3>Натуральне мило</h3>
      <p>80 грн</p>
      <button class="btn" onclick="addToCart('Натуральне мило', 80)">В кошик</button>
    </div>
  </div>

  <div id="cart">
    <h3>Кошик</h3>
    <ul id="cart-items"></ul>
    <p><strong>Разом: <span id="total">0</span> грн</strong></p>
    <button class="btn" onclick="showCheckout()">Оформити замовлення</button>

    <form id="checkout-form">
      <h4>Оформлення замовлення</h4>
      <input type="text" id="name" placeholder="Ваше ім’я" required>
      <input type="tel" id="phone" placeholder="Телефон" required>
      <textarea id="address" placeholder="Адреса доставки" required></textarea>
      <button type="button" class="btn" onclick="submitOrder()">Відправити</button>
    </form>
  </div>

  <script>
    let cart = [];

    function addToCart(name, price) {
      cart.push({ name, price });
      renderCart();
    }

    function renderCart() {
      const cartItems = document.getElementById('cart-items');
      const total = document.getElementById('total');
      cartItems.innerHTML = '';
      let sum = 0;
      cart.forEach(item => {
        let li = document.createElement('li');
        li.textContent = item.name + ' - ' + item.price + ' грн';
        cartItems.appendChild(li);
        sum += item.price;
      });
      total.textContent = sum;
    }

    function showCheckout() {
      if (cart.length === 0) {
        alert('Ваш кошик порожній!');
        return;
      }
      document.getElementById('checkout-form').style.display = 'block';
    }

    function submitOrder() {
      const name = document.getElementById('name').value;
      const phone = document.getElementById('phone').value;
      const address = document.getElementById('address').value;
      if (!name || !phone || !address) {
        alert('Будь ласка, заповніть всі поля!');
        return;
      }
      alert(`Дякуємо, ${name}! Ваше замовлення оформлене. (У цій демо-версії воно не відправляється на email)`);
      cart = [];
      renderCart();
      document.getElementById('checkout-form').reset();
      document.getElementById('checkout-form').style.display = 'none';
    }
  </script>
</body>
</html>
