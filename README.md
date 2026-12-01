<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PetBot AI - Asistente Inteligente</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI',sans-serif;
}

body{
    background:linear-gradient(135deg,#4CAF50,#2E7D32);
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
}

.container{
    width:900px;
    max-width:95%;
    height:700px;
    background:white;
    border-radius:20px;
    overflow:hidden;
    box-shadow:0 20px 40px rgba(0,0,0,0.25);
    display:flex;
}

.sidebar{
    width:280px;
    background:#1f2937;
    color:white;
    padding:25px;
}

.logo{
    text-align:center;
    margin-bottom:30px;
}

.logo h1{
    font-size:28px;
}

.logo p{
    color:#cbd5e1;
    margin-top:5px;
}

.card{
    background:#374151;
    border-radius:12px;
    padding:15px;
    margin-bottom:15px;
}

.card h3{
    margin-bottom:8px;
    color:#8df0a1;
}

.chat-area{
    flex:1;
    display:flex;
    flex-direction:column;
}

.header{
    padding:20px;
    border-bottom:1px solid #eee;
}

.header h2{
    color:#2E7D32;
}

.chat-box{
    flex:1;
    overflow-y:auto;
    padding:20px;
    background:#f5f7fb;
}

.message{
    max-width:75%;
    padding:12px 15px;
    margin-bottom:15px;
    border-radius:15px;
    line-height:1.4;
}

.bot{
    background:white;
    border-left:4px solid #4CAF50;
}

.user{
    background:#d1fae5;
    margin-left:auto;
}

.input-area{
    display:flex;
    padding:15px;
    border-top:1px solid #ddd;
    background:white;
}

input{
    flex:1;
    padding:14px;
    border:1px solid #ccc;
    border-radius:10px;
    font-size:15px;
}

button{
    margin-left:10px;
    background:#4CAF50;
    color:white;
    border:none;
    padding:14px 20px;
    border-radius:10px;
    cursor:pointer;
    font-weight:bold;
}

button:hover{
    background:#388E3C;
}

.badge{
    display:inline-block;
    background:#e8f5e9;
    color:#2E7D32;
    padding:5px 10px;
    border-radius:20px;
    font-size:12px;
    margin-top:8px;
}

@media(max-width:768px){

.container{
    flex-direction:column;
    height:95vh;
}

.sidebar{
    width:100%;
}

}
</style>
</head>

<body>

<div class="container">

<div class="sidebar">

<div class="logo">
<h1>🐾 PetBot AI</h1>
<p>Asistente Inteligente para Mascotas</p>
</div>

<div class="card">
<h3>Objetivo</h3>
<p>Reducir reclamos y mejorar la experiencia de los clientes mediante IA Generativa.</p>
</div>

<div class="card">
<h3>Consultas</h3>
<p>📦 Estado de pedidos</p>
<p>🚚 Entregas</p>
<p>⚠️ Reclamos</p>
<p>🐶 Recomendaciones</p>
</div>

<div class="card">
<h3>Beneficios</h3>
<p>✔ Atención 24/7</p>
<p>✔ Menos carga operativa</p>
<p>✔ Mejor experiencia del cliente</p>
</div>

</div>

<div class="chat-area">

<div class="header">
<h2>Chat de Atención al Cliente</h2>
<div class="badge">Prototipo IA Generativa</div>
</div>

<div class="chat-box" id="chatBox">

<div class="message bot">
¡Hola! Soy PetBot AI 🐾<br><br>
Puedo ayudarte con pedidos, reclamos, envíos y recomendaciones para tu mascota.
</div>

</div>

<div class="input-area">

<input
type="text"
id="userInput"
placeholder="Escribe tu consulta..."
onkeypress="if(event.key==='Enter') sendMessage()">

<button onclick="sendMessage()">Enviar</button>

</div>

</div>

</div>

<script>

function addMessage(text,type){

const chatBox = document.getElementById('chatBox');

const message = document.createElement('div');

message.classList.add('message');
message.classList.add(type);

message.innerHTML = text;

chatBox.appendChild(message);

chatBox.scrollTop = chatBox.scrollHeight;

}

function generateResponse(text){

let msg = text.toLowerCase();

if(
msg.includes('pedido') ||
msg.includes('envio') ||
msg.includes('envío') ||
msg.includes('entrega')
){

return `
📦 Detecté una consulta sobre pedidos.<br><br>
Según la información disponible, tu pedido se
