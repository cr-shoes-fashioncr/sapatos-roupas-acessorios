# sapatos-roupas-acessorios
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CR Shoes Fashion</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: Arial, sans-serif;
}

body{
    background:#f5f5f5;
}

header{
    background:#000;
    color:#fff;
    padding:20px;
    text-align:center;
}

header h1{
    font-size:2rem;
}

nav{
    margin-top:15px;
}

nav a{
    color:#fff;
    text-decoration:none;
    margin:0 10px;
    font-weight:bold;
}

.banner{
    background:linear-gradient(to right,#111,#444);
    color:white;
    text-align:center;
    padding:80px 20px;
}

.banner h2{
    font-size:2.5rem;
    margin-bottom:15px;
}

.banner p{
    font-size:1.2rem;
    margin-bottom:20px;
}

.btn{
    display:inline-block;
    background:#28a745;
    color:white;
    padding:12px 25px;
    border-radius:5px;
    text-decoration:none;
    font-weight:bold;
}

.categorias{
    padding:50px 20px;
    text-align:center;
}

.categorias h2{
    margin-bottom:30px;
}

.grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
    gap:20px;
}

.card{
    background:white;
    border-radius:10px;
    padding:20px;
    box-shadow:0 0 10px rgba(0,0,0,0.1);
}

.card h3{
    margin-bottom:10px;
}

.produtos{
    padding:50px 20px;
}

.produtos h2{
    text-align:center;
    margin-bottom:30px;
}

.preco{
    color:#28a745;
    font-size:1.3rem;
    font-weight:bold;
    margin:10px 0;
}

footer{
    background:#000;
    color:white;
    text-align:center;
    padding:20px;
}

.whatsapp{
    position:fixed;
    bottom:20px;
    right:20px;
    background:#25D366;
    color:white;
    text-decoration:none;
    padding:15px 20px;
    border-radius:50px;
    font-weight:bold;
}

@media(max-width:768px){

    header h1{
        font-size:1.5rem;
    }

    nav a{
        display:block;
        margin:10px 0;
    }

    .banner h2{
        font-size:1.8rem;
    }

    .banner p{
        font-size:1rem;
    }
}
</style>
</head>

<body>

<header>
    <h1>CR Shoes Fashion</h1>
    <p>Moda e Calçados para Toda a Família</p>

    <nav>
        <a href="#">Início</a>
        <a href="#">Produtos</a>
        <a href="#">Masculino</a>
        <a href="#">Feminino</a>
        <a href="#">Promoções</a>
        <a href="#">Contato</a>
    </nav>
</header>

<section class="banner">
    <h2>Encontre o Seu Estilo</h2>
    <p>Os melhores calçados e roupas com preços acessíveis.</p>
    <a class="btn" href="#">Comprar Agora</a>
</section>

<section class="categorias">
    <h2>Categorias</h2>

    <div class="grid">

        <div class="card">
            <h3>👟 Calçados Masculinos</h3>
            <p>Tênis, sandálias e sapatos.</p>
        </div>

        <div class="card">
            <h3>👠 Calçados Femininos</h3>
            <p>Sandálias, rasteirinhas e tênis.</p>
        </div>

        <div class="card">
            <h3>👕 Moda Masculina</h3>
            <p>Camisas, bermudas e calças.</p>
        </div>

        <div class="card">
            <h3>👗 Moda Feminina</h3>
            <p>Vestidos, blusas e conjuntos.</p>
        </div>

    </div>
</section>

<section class="produtos">
    <h2>Produtos em Destaque</h2>

    <div class="grid">

        <div class="card">
            <h3>Tênis Casual Masculino</h3>
            <p>⭐⭐⭐⭐⭐</p>
            <p class="preco">R$ 99,90</p>
            <a class="btn" href="#">Ver Oferta</a>
        </div>

        <div class="card">
            <h3>Sandália Feminina</h3>
            <p>⭐⭐⭐⭐⭐</p>
            <p class="preco">R$ 69,90</p>
            <a class="btn" href="#">Ver Oferta</a>
        </div>

        <div class="card">
            <h3>Conjunto Feminino</h3>
            <p>⭐⭐⭐⭐⭐</p>
            <p class="preco">R$ 79,90</p>
            <a class="btn" href="#">Ver Oferta</a>
        </div>

        <div class="card">
            <h3>Camisa Polo</h3>
            <p>⭐⭐⭐⭐⭐</p>
            <p class="preco">R$ 59,90</p>
            <a class="btn" href="#">Ver Oferta</a>
        </div>

    </div>
</section>

<footer>
    <h3>CR Shoes Fashion</h3>
    <p>WhatsApp: (99) 98466-5733</p>
    <p>Grajaú - MA</p>
    <p>© 2026 Todos os Direitos Reservados</p>
</footer>

<a class="whatsapp"
href="https://wa.me/5599984665733"
target="_blank">
WhatsApp
</a>

</body>
</html>
