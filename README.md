<!DOCTYPE html>
<html lang="pt-BR">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sabores da Keselly</title>

    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- CABEÇALHO -->
    <header>

        <div class="logo">
            <span>🍰</span>
            <h1>Sabores da Keselly</h1>
        </div>

        <p>Receitas deliciosas para deixar seu dia mais saboroso.</p>

    </header>


    <!-- MENU -->
    <nav>
        <a href="#inicio">Início</a>
        <a href="#receitas">Receitas</a>
        <a href="#dicas">Dicas</a>
        <a href="#sobre">Sobre</a>
    </nav>


    <!-- CONTEÚDO PRINCIPAL -->
    <main id="inicio">


        <!-- LADO ESQUERDO -->
        <aside>

            <section id="sobre">

                <h2>Sobre</h2>

                <p>
                    Bem-vindo ao Sabores da Keselly!
                    Aqui você encontra receitas deliciosas,
                    dicas de cozinha e ideias para preparar
                    comidas especiais em casa.
                </p>

            </section>


            <!-- GALERIA -->
            <section class="galeria">

                <h2>Minha Galeria</h2>

                <img
                    src="https://images.unsplash.com/photo-1551024506-0bccd828d307?auto=format&fit=crop&w=500&q=80"
                    alt="Donuts">

                <img
                    src="https://images.unsplash.com/photo-1565958011703-44f9829ba187?auto=format&fit=crop&w=500&q=80"
                    alt="Bolo">

                <img
                    src="https://images.unsplash.com/photo-1513104890138-7c749659a591?auto=format&fit=crop&w=500&q=80"
                    alt="Pizza">

            </section>

        </aside>



        <!-- POSTAGENS -->
        <section class="postagens" id="receitas">


            <!-- RECEITA 1 -->
            <article>

                <h2>Bolo de chocolate fácil e delicioso</h2>

                <p class="data">
                    Keselly Passos Andrade, 18 de setembro de 2026
                </p>

                <img
                    class="imagem-post"
                    src="https://images.unsplash.com/photo-1578985545062-69928b1d9587?auto=format&fit=crop&w=1000&q=80"
                    alt="Bolo de chocolate">

                <h3>Ingredientes</h3>

                <p>
                    2 xícaras de farinha de trigo,
                    1 xícara de açúcar, 1 xícara de chocolate
                    em pó, 2 ovos, 1 xícara de leite
                    e 3 colheres de manteiga.
                </p>

                <h3>Modo de preparo</h3>

                <p>
                    Misture os ingredientes até formar uma massa
                    uniforme. Coloque em uma forma untada e leve
                    ao forno preaquecido até assar.
                </p>

            </article>



            <!-- RECEITA 2 -->
            <article id="dicas">

                <h2>Pizza caseira simples</h2>

                <p class="data">
                    Keselly Passos Andrade, 18 de setembro de 2026
                </p>

                <img
                    class="imagem-post"
                    src="https://images.unsplash.com/photo-1579751626657-72bc17010498?auto=format&fit=crop&w=1000&q=80"
                    alt="Pizza caseira">

                <h3>Ingredientes</h3>

                <p>
                    Farinha de trigo, água, fermento,
                    sal, molho de tomate, queijo e
                    os recheios de sua preferência.
                </p>

                <h3>Modo de preparo</h3>

                <p>
                    Prepare a massa, abra em uma forma,
                    coloque o molho e o recheio.
                    Leve ao forno até a massa assar
                    e o queijo derreter.
                </p>

            </article>



            <!-- RECEITA 3 -->
            <article>

                <h2>Brigadeiro de chocolate</h2>

                <p class="data">
                    Keselly Passos Andrade, 18 de setembro de 2026
                </p>

                <img
                    class="imagem-post"
                    src="https://images.unsplash.com/photo-1575377427642-087cf684f29d?auto=format&fit=crop&w=1000&q=80"
                    alt="Brigadeiros">

                <h3>Uma sobremesa deliciosa</h3>

                <p>
                    O brigadeiro é uma sobremesa muito
                    conhecida no Brasil. É feito com
                    leite condensado, chocolate em pó
                    e manteiga.
                </p>

                <p>
                    Misture os ingredientes em uma panela
                    até engrossar. Depois, deixe esfriar
                    e faça bolinhas ou sirva de colher.
                </p>

            </article>


        </section>

    </main>



    <!-- RODAPÉ -->
    <footer>

        <p>
            © 2026 Sabores da Keselly - Todos os direitos reservados.
        </p>

        <p>
            📍 Endereço: Rua dos Sabores, nº 50,
            Centro, Cocal - PI.
        </p>

    </footer>


</body>

</html>/* CONFIGURAÇÕES GERAIS */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, Helvetica, sans-serif;
    background-color: #f2f2f2;
    color: #222;
}


/* CABEÇALHO */

header {
    background: linear-gradient(135deg, #f6a800, #ffc34d);
    text-align: center;
    padding: 45px 20px;
    color: white;
}

.logo {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 10px;
}

.logo span {
    font-size: 35px;
}

.logo h1 {
    font-size: 32px;
}

header p {
    margin-top: 12px;
    font-size: 16px;
}


/* MENU */

nav {
    background-color: #292929;
    display: flex;
    justify-content: center;
    gap: 5px;
}

nav a {
    color: white;
    text-decoration: none;
    padding: 15px 25px;
    display: block;
}

nav a:hover {
    background-color: #f6a800;
}


/* CONTEÚDO */

main {
    width: 90%;
    max-width: 1200px;
    margin: 30px auto;
    display: grid;
    grid-template-columns: 280px 1fr;
    gap: 25px;
}


/* LATERAL */

aside {
    background-color: white;
    padding: 20px;
    height: fit-content;
    border-radius: 5px;
}

aside h2 {
    margin-bottom: 15px;
    font-size: 22px;
}

aside p {
    line-height: 1.6;
    color: #555;
}


/* GALERIA */

.galeria {
    margin-top: 30px;
}

.galeria img {
    width: 100%;
    height: 100px;
    object-fit: cover;
    display: block;
    margin-top: 12px;
    border-radius: 4px;
}


/* POSTAGENS */

.postagens {
    background-color: white;
    padding: 25px;
    border-radius: 5px;
}

article {
    margin-bottom: 45px;
}

article:last-child {
    margin-bottom: 0;
}

article h2 {
    font-size: 25px;
    text-transform: uppercase;
    margin-bottom: 8px;
}

.data {
    color: #777;
    font-size: 14px;
    margin-bottom: 15px;
}


/* IMAGENS DOS POSTS */

.imagem-post {
    width: 100%;
    height: 220px;
    object-fit: cover;
    border-radius: 5px;
    margin-bottom: 15px;
}


/* TEXTOS */

article h3 {
    font-size: 19px;
    margin-bottom: 10px;
}

article p {
    line-height: 1.6;
    margin-bottom: 10px;
    color: #444;
}


/* RODAPÉ */

footer {
    background-color: #292929;
    color: white;
    text-align: center;
    padding: 25px;
    margin-top: 40px;
}

footer p {
    margin-bottom: 8px;
}


/* RESPONSIVIDADE */

@media (max-width: 700px) {

    .logo h1 {
        font-size: 25px;
    }

    nav {
        flex-direction: column;
        text-align: center;
    }

    nav a {
        padding: 12px;
    }

    main {
        width: 95%;
        grid-template-columns: 1fr;
    }

    article h2 {
        font-size: 21px;
    }

    .imagem-post {
        height: 180px;
    }

}
/* JAVASCRIPT - SABORES DA KESELLY */

// MENU DE NAVEGAÇÃO
const links = document.querySelectorAll("nav a");

links.forEach(link => {
    link.addEventListener("click", function(event) {
        const secao = document.querySelector(
            this.getAttribute("href")
        );

        if (secao) {
            event.preventDefault();

            secao.scrollIntoView({
                behavior: "smooth"
            });
        }
    });
});


// MENSAGEM DE BOAS-VINDAS
const titulo = document.querySelector(".logo h1");

titulo.addEventListener("click", function() {
    alert("Bem-vindo ao Sabores da Keselly! 🍰");
});


// INTERAÇÃO COM A GALERIA
const imagens = document.querySelectorAll(".galeria img");

imagens.forEach(imagem => {
    imagem.addEventListener("click", function() {
        alert("Que delícia! Confira nossas receitas!");
    });
});


// CONTAR AS RECEITAS
const receitas = document.querySelectorAll(".postagens article");

console.log("Quantidade de receitas: " + receitas.length);


// MENSAGEM DE CARREGAMENTO
console.log("Sabores da Keselly carregado com sucesso!");
