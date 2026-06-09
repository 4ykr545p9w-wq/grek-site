# grek-site<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GREK — Ремонт квартир та будинків у Луцьку</title>

<meta name="description" content="Ремонт квартир та будинків у Луцьку. Монтаж гіпсокартону, штукатурка, стяжка підлоги, фасадні роботи та ремонт під ключ. Телефон: 0756236787">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body{
    background:#f4f4f4;
    color:#333;
    line-height:1.6;
}

header{
    background:linear-gradient(rgba(0,0,0,.65),rgba(0,0,0,.65)),
    url('https://images.unsplash.com/photo-1504307651254-35680f356dfd');
    background-size:cover;
    background-position:center;
    color:#fff;
    text-align:center;
    padding:120px 20px;
}

header h1{
    font-size:55px;
    margin-bottom:15px;
}

header p{
    font-size:22px;
    margin-bottom:30px;
}

.btn{
    display:inline-block;
    padding:15px 30px;
    margin:5px;
    border-radius:6px;
    text-decoration:none;
    color:white;
    font-weight:bold;
}

.call{background:#28a745;}
.viber{background:#7360f2;}
.telegram{background:#229ED9;}
.quote{background:#ff9800;}

section{
    max-width:1200px;
    margin:auto;
    padding:70px 20px;
}

h2{
    text-align:center;
    margin-bottom:40px;
    color:#222;
}

.grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.card{
    background:white;
    padding:25px;
    border-radius:10px;
    box-shadow:0 2px 10px rgba(0,0,0,.1);
}

.card h3{
    color:#ff9800;
    margin-bottom:10px;
}

.gallery{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
    gap:15px;
}

.gallery img{
    width:100%;
    height:250px;
    object-fit:cover;
    border-radius:10px;
}

.reviews .card{
    border-left:5px solid #ff9800;
}

form{
    background:white;
    padding:30px;
    border-radius:10px;
    max-width:700px;
    margin:auto;
}

form input,
form textarea{
    width:100%;
    padding:15px;
    margin-bottom:15px;
    border:1px solid #ccc;
    border-radius:5px;
}

form button{
    background:#ff9800;
    color:white;
    border:none;
    padding:15px 30px;
    cursor:pointer;
    border-radius:5px;
}

.contacts{
    background:#222;
    color:white;
    text-align:center;
}

footer{
    background:#111;
    color:white;
    text-align:center;
    padding:20px;
}

.floating{
    position:fixed;
    bottom:20px;
    right:20px;
    display:flex;
    flex-direction:column;
    gap:10px;
}

.floating a{
    text-decoration:none;
    color:white;
    padding:12px 15px;
    border-radius:50px;
    font-size:14px;
}

@media(max-width:768px){
    header h1{
        font-size:38px;
    }
}
</style>
</head>

<body>

<header>
    <h1>GREK</h1>
    <p>Ремонт квартир та будинків у Луцьку</p>

    <a href="tel:0756236787" class="btn call">Зателефонувати</a>
    <a href="viber://chat?number=380756236787" class="btn viber">Viber</a>
    <a href="https://t.me/" class="btn telegram">Telegram</a>
    <a href="#form" class="btn quote">Отримати кошторис</a>
</header>

<section>
    <h2>Наші послуги</h2>

    <div class="grid">
        <div class="card">
            <h3>Монтаж гіпсокартону</h3>
            <p>Стелі, перегородки, короби, відкоси.</p>
        </div>

        <div class="card">
            <h3>Штукатурні роботи</h3>
            <p>