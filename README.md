<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ALISTORE PANEL FF</title>

<style>
body {
  background: #0a0a0a;
  color: white;
  font-family: Arial;
  text-align: center;
}

h1 {
  color: red;
}

.box {
  border: 1px solid red;
  margin: 20px;
  padding: 20px;
  border-radius: 10px;
}

input, select {
  padding: 10px;
  margin: 10px;
  width: 80%;
  border-radius: 5px;
  border: none;
}

button {
  padding: 10px 20px;
  background: red;
  border: none;
  color: white;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background: darkred;
}
</style>
</head>

<body>

<h1>🔥 ALISTORE PANEL FF 🔥</h1>

<div class="box">
<h3>Cek ID Free Fire</h3>
<input type="text" placeholder="Masukkan ID">
<button onclick="alert('Fitur demo 😄')">Cek</button>
</div>

<div class="box">
<h3>Kalkulator Diamond</h3>
<input type="number" id="diamond" placeholder="Jumlah Diamond">
<button onclick="hitung()">Hitung Harga</button>
<p id="hasil"></p>
</div>

<div class="box">
<h3>Order Top Up</h3>

<input type="text" id="idff" placeholder="ID Free Fire">
<input type="text" id="nick" placeholder="Nickname">
<select id="dm">
  <option value="70 DM">70 Diamond</option>
  <option value="140 DM">140 Diamond</option>
  <option value="355 DM">355 Diamond</option>
</select>

<button onclick="order()">Order Sekarang</button>
</div>

<script>
function hitung() {
  let dm = document.getElementById("diamond").value;
  let harga = dm * 150; // contoh harga
  document.getElementById("hasil").innerHTML =
    "Harga: Rp " + harga;
}

function order() {
  let id = document.getElementById("idff").value;
  let nick = document.getElementById("nick").value;
  let dm = document.getElementById("dm").value;

  let pesan = `Halo Admin, saya mau order:%0AID: ${id}%0ANick: ${nick}%0APaket: ${dm}`;

  window.open("https://wa.me/6283157396519?text=" + pesan);
}
</script>

</body>
</html>
