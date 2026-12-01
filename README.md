
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MYTHICAL CRAFT | Loja</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #080808;
  color: white;
  font-family: Arial, sans-serif;
}

header {
  background: #111;
  padding: 22px 15px;
  text-align: center;
  border-bottom: 2px solid #e00000;
}

.logo {
  font-size: 29px;
  font-weight: 900;
  color: #ff2020;
  letter-spacing: 2px;
}

header p {
  color: #aaa;
  margin-top: 7px;
  font-size: 13px;
}

.hero {
  text-align: center;
  padding: 55px 20px;
  background: linear-gradient(135deg,#180000,#080808,#200000);
}

.hero h1 {
  font-size: 32px;
  margin-bottom: 12px;
}

.hero h1 span {
  color: #ff2020;
}

.hero p {
  color: #bbb;
  line-height: 1.6;
}

.section {
  padding: 35px 18px;
  max-width: 900px;
  margin: auto;
}

.section h2 {
  text-align: center;
  margin-bottom: 25px;
  font-size: 25px;
}

.section h2 span {
  color: #ff2020;
}

.products {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(240px,1fr));
  gap: 20px;
}

.product {
  background: #141414;
  border: 1px solid #333;
  border-radius: 13px;
  padding: 25px 20px;
  text-align: center;
  transition: .3s;
}

.product:hover {
  border-color: #ff2020;
  transform: translateY(-5px);
}

.product .emoji {
  font-size: 55px;
  margin-bottom: 15px;
}

.product h3 {
  font-size: 22px;
  margin-bottom: 12px;
}

.price {
  color: #ff3030;
  font-size: 29px;
  font-weight: bold;
  margin: 15px 0;
}

.product ul {
  list-style: none;
  color: #bbb;
  line-height: 2;
  font-size: 14px;
}

.buy {
  display: block;
  margin-top: 20px;
  background: #d90000;
  color: white;
  text-decoration: none;
  padding: 13px;
  border-radius: 8px;
  font-weight: bold;
}

.buy:hover {
  background: #ff2525;
}

.payment {
  background: #151515;
  border: 1px solid #333;
  border-left: 4px solid #e00000;
  border-radius: 10px;
  padding: 22px;
  line-height: 1.8;
}

.payment h3 {
  color: #ff3030;
  margin-bottom: 12px;
}

.payment p {
  color: #ccc;
}

.discord {
  display: block;
  text-align: center;
  background: #d90000;
  color: white;
  padding: 16px;
  border-radius: 9px;
  text-decoration: none;
  font-weight: bold;
  margin-top: 20px;
}

.discord:hover {
  background: #ff2525;
}

footer {
  text-align: center;
  padding: 25px;
  background: #111;
  border-top: 1px solid #333;
  color: #777;
  font-size: 13px;
  margin-top: 35px;
}

footer span {
  color: #ff3030;
}
</style>
</head>

<body>

<header>
  <div class="logo">MYTHICAL CRAFT</div>
  <p>SUA LOJA OFICIAL DE MINECRAFT</p>
</header>

<section class="hero">
  <h1>DOMINE O <span>MUNDO!</span></h1>
  <p>
    Os melhores kits para sua aventura.<br>
    Escolha seu kit e fortaleça seu inventário!
  </p>
</section>

<section class="section">
  <h2>NOSSOS <span>PRODUTOS</span></h2>

  <div class="products">

    <div class="product">
      <div class="emoji">💎</div>
      <h3>Kit Diamante</h3>
      <div class="price">R$ 2,00</div>

      <ul>
        <li>Armadura completa de diamante</li>
        <li>Espada de diamante</li>
        <li>Picareta de diamante</li>
        <li>Machado de diamante</li>
        <li>Pá de diamante</li>
        <li>Enxada de diamante</li>
        <li>128 maçãs douradas</li>
      </ul>

      <a class="buy" href="#pagamento">COMPRAR KIT</a>
    </div>

    <div class="product">
      <div class="emoji">⚔️</div>
      <h3>Kit Netherite</h3>
      <div class="price">R$ 5,00</div>

      <ul>
        <li>Armadura completa de netherite</li>
        <li>Espada de netherite</li>
        <li>Picareta de netherite</li>
        <li>Machado de netherite</li>
        <li>Pá de netherite</li>
        <li>Enxada de netherite</li>
        <li>128 maçãs douradas</li>
      </ul>

      <a class="buy" href="#pagamento">COMPRAR KIT</a>
    </div>

  </div>

  <p style="text-align:center;color:#888;margin-top:18px;font-size:12px">
    * Encantamentos não incluídos.
  </p>
</section>

<section class="section" id="pagamento">
  <h2>PAGAMENTO <span>PIX</span></h2>

  <div class="payment">
    <h3>💳 Como realizar sua compra?</h3>
    <p>
      1. Escolha o kit desejado.<br>
      2. Entre em nosso Discord.<br>
      3. Abra um ticket para solicitar a compra.<br>
      4. Nossa equipe informará os dados para pagamento PIX.<br>
      5. Envie o comprovante e seu nick do Minecraft.<br>
      6. Aguarde a entrega do seu kit!
    </p>

    <br>
    <h3>🔑 CHAVE PIX</h3>
    <p>A chave PIX será disponibilizada pela administração.</p>

    <a class="discord"
       href="https://discord.gg/2ZNEsR5f5M"
       target="_blank">
       ENTRAR NO DISCORD
    </a>
  </div>
</section>

<footer>
  <p>© 2026 <span>MYTHICAL CRAFT</span></p>
  <p>Todos os direitos reservados.</p>
</footer>

</body>
</html>
