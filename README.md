<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Cake Shop</title>
  <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #f7f7f7;
      margin: 0;
      padding: 0;
    }

    header {
      background-color: #b22222;
      color: white;
      text-align: center;
      padding: 15px;
      font-size: 28px;
      font-weight: bold;
      letter-spacing: 2px;
    }

    .cakes {
      display: flex;
      justify-content: center;
      gap: 20px;
      margin-top: 20px;
      flex-wrap: wrap;
    }

    .cake-item {
      text-align: center;
      background: white;
      padding: 10px;
      border-radius: 10px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
      width: 200px;
    }

    .cake-item img {
      width: 100%;
      height: 150px;
      object-fit: cover;
      border-radius: 10px;
    }

    h2 {
      text-align: center;
      color: #0044cc;
      margin-top: 30px;
    }

    .order-form {
      background-color: white;
      width: 400px;
      margin: 20px auto;
      padding: 25px;
      border-radius: 15px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.15);
    }

    .order-form label {
      display: block;
      margin-bottom: 5px;
      font-weight: bold;
    }

    .order-form input {
      width: 100%;
      padding: 8px;
      margin-bottom: 15px;
      border: 1px solid #ccc;
      border-radius: 5px;
    }

    .order-form button {
      width: 100%;
      padding: 10px;
      background-color: #3578e5;
      color: white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      font-size: 16px;
    }

    .order-form button:hover {
      background-color: #2851a3;
    }

    .result {
      text-align: center;
      margin-top: 15px;
    }

    .result h3 {
      color: green;
    }

    .total {
      background-color: #28a745;
      color: white;
      display: inline-block;
      padding: 8px 15px;
      border-radius: 8px;
      font-weight: bold;
    }
  </style>
</head>
<body>

  <header>CAKE SHOP</header>

  <div class="cakes">
    <div class="cake-item">
      <img src="Screenshot 2025-11-06 210547.png" alt="Rainbow Cake">
      <p>Rainbow Cake — Rs. 300</p>
    </div>
    <div class="cake-item">
      <img src="Screenshot 2025-11-06 210646.png" alt="Chocolate Cake">
      <p>Chocolate Cake — Rs. 200</p>
    </div>
    <div class="cake-item">
      <img src="Screenshot 2025-11-06 205717.png" alt="Red Velvet Cake">
      <p>Red Velvet Cake — Rs. 250</p>
    </div>
    <div class="cake-item">
      <img src="Screenshot 2025-11-06 210857.png" alt="Black Forest Cake">
      <p>Black Forest Cake — Rs. 350</p>
    </div>
  </div>

  <h2>Order Cake</h2>

  <div class="order-form">
    <label>Rainbow Cake (Quantity)</label>
    <input type="number" id="rainbow" min="0" value="0">

    <label>Chocolate Cake (Quantity)</label>
    <input type="number" id="chocolate" min="0" value="0">

    <label>Red Velvet Cake (Quantity)</label>
    <input type="number" id="redvelvet" min="0" value="0">

    <label>Black Forest Cake (Quantity)</label>
    <input type="number" id="blackforest" min="0" value="0">

    <button id="orderBtn">Place Order</button>

    <div class="result" style="display:none;">
      <h3>Purchase Order Bill!!!</h3>
      <div class="total">Total Price: Rs. <span id="totalPrice">0</span></div>
    </div>
  </div>

  <script>
    $(document).ready(function() {
      $("#orderBtn").click(function() {
        // Prices
        const rainbowPrice = 300;
        const chocolatePrice = 200;
        const redVelvetPrice = 250;
        const blackForestPrice = 350;

        // Quantities
        let rainbowQty = parseInt($("#rainbow").val()) || 0;
        let chocolateQty = parseInt($("#chocolate").val()) || 0;
        let redVelvetQty = parseInt($("#redvelvet").val()) || 0;
        let blackForestQty = parseInt($("#blackforest").val()) || 0;

        // Total calculation
        let total = (rainbowQty * rainbowPrice) + 
                    (chocolateQty * chocolatePrice) + 
                    (redVelvetQty * redVelvetPrice) + 
                    (blackForestQty * blackForestPrice);

        // Display result
        $(".result").show();
        $("#totalPrice").text(total);
      });
    });
  </script>
</body>
</html>
