# Index.html  
  
<!DOCTYPE html>  
<html lang="es">  
<head>  
<meta charset="UTF-8">  
<title>Valentine Edition 💖</title>  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
  
<style>  
* {  
  box-sizing: border-box;  
}  
  
body {  
  margin: 0;  
  font-family: 'Georgia', serif;  
  background: #fdecef;  
  display: flex;  
  justify-content: center;  
  align-items: center;  
  min-height: 100vh;  
  padding: 15px;  
  overflow: hidden;  
}  
  
/* 💕 FONDO DE CORAZONES */  
body::before {  
  content: "💗 💖 💕 💘 ❤️ 💞 💓";  
  position: fixed;  
  top: -30%;  
  left: 0;  
  width: 100%;  
  height: 160%;  
  font-size: 32px;  
  opacity: 0.15;  
  animation: floatHearts 20s linear infinite;  
  white-space: nowrap;  
  pointer-events: none;  
}  
  
@keyframes floatHearts {  
  0% { transform: translateY(0); }  
  100% { transform: translateY(100%); }  
}  
  
.container {  
  width: 100%;  
  max-width: 380px;  
  background: #ffe4ea;  
  border-radius: 22px;  
  padding: 22px 18px;  
  text-align: center;  
  box-shadow: 0 12px 30px rgba(0,0,0,0.15);  
  position: relative;  
  z-index: 1;  
}  
  
.page {  
  display: none;  
  animation: fade 0.4s ease;  
}  
  
.page.active {  
  display: block;  
}  
  
@keyframes fade {  
  from { opacity: 0; transform: translateY(8px); }  
  to { opacity: 1; transform: translateY(0); }  
}  
  
h1 {  
  color: #b3002d;  
  font-size: 24px;  
  margin-bottom: 10px;  
}  
  
h2 {  
  color: #b3002d;  
  font-size: 20px;  
  margin-bottom: 10px;  
}  
  
p {  
  color: #5a1a1a;  
  line-height: 1.6;  
  font-size: 15px;  
  margin: 6px 0;  
}  
  
.heart {  
  font-size: 55px;  
  cursor: pointer;  
  animation: pulse 1.5s infinite;  
  margin: 15px 0;  
}  
  
@keyframes pulse {  
  0% { transform: scale(1); }  
  50% { transform: scale(1.2); }  
  100% { transform: scale(1); }  
}  
  
button {  
  width: 100%;  
  margin: 8px 0;  
  padding: 14px;  
  border-radius: 30px;  
  border: none;  
  background: #d4003a;  
  color: white;  
  font-size: 15px;  
  cursor: pointer;  
}  
  
button:hover {  
  background: #a8002d;  
}  
  
.nav {  
  margin-top: 15px;  
}  
  
.nav button {  
  width: auto;  
  padding: 10px 18px;  
  font-size: 14px;  
}  
  
.small {  
  font-size: 12px;  
  opacity: 0.8;  
  margin-top: 10px;  
}  
</style>  
</head>  
  
<body>  
  
<div class="container">  
  
  <!-- PÁGINA 1 -->  
  <div class="page active">  
    <h2>Te tengo una sorpresa 💌</h2>  
    <p>Para descubrirla da click sobre el corazón</p>  
    <div class="heart" onclick="goPage(2)">❤️</div>  
    <p class="small">De Jose Angel · Para Dulce María</p>  
  </div>  
  
  <!-- PÁGINA 2 -->  
  <div class="page">  
    <h1>Valentine Edition</h1>  
    <p>  
      Después de que el mundo hiciera su magia y los caminos se cruzaran,  
      quedó claro algo: quiero vivir este 14 de febrero contigo.  
    </p>  
    <div class="nav">  
      <button onclick="goPage(1)">⬅ Anterior</button>  
      <button onclick="goPage(3)">Siguiente ➡</button>  
    </div>  
  </div>  
  
  <!-- PÁGINA 3 -->  
  <div class="page">  
    <h2>5 razones por las que eres mi elección perfecta</h2>  
    <p>1. Tienes la sonrisa más linda del universo ✨</p>  
    <p>2. Haces que mi corazón lata más rápido 💓</p>  
    <p>3. Contigo cualquier día se siente especial</p>  
    <p>4. Eres mi persona favorita</p>  
    <p>5. No imagino este San Valentín sin ti</p>  
    <div class="nav">  
      <button onclick="goPage(2)">⬅ Anterior</button>  
      <button onclick="goPage(4)">Siguiente ➡</button>  
    </div>  
  </div>  
  
  <!-- PÁGINA 4 -->  
  <div class="page">  
    <h2>La gran pregunta…</h2>  
    <p>  
      Después de analizar los hechos y confirmar la química innegable…  
    </p>  
    <h1>¿Quieres ser mi San Valentín? 💘</h1>  
  
    <button onclick="sayYes()">OBVIO, LO ESTABA ESPERANDO</button>  
    <button onclick="sayYes()">SÍ, POR SUPUESTOOO</button>  
  
    <div class="nav">  
      <button onclick="goPage(3)">⬅ Anterior</button>  
    </div>  
  </div>  
  
  <!-- PÁGINA FINAL -->  
  <div class="page">  
    <h1>💖 ¡Sabía que dirías que sí! 💖</h1>  
    <p>  
      Prepárate para un San Valentín lleno de amor,  
      risas y recuerdos que se quedan para siempre.  
    </p>  
    <p class="small">Con amor, Jose Angel</p>  
  </div>  
  
</div>  
  
<script>  
function goPage(num) {  
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));  
  document.querySelectorAll('.page')[num - 1].classList.add('active');  
}  
  
function sayYes() {  
  goPage(5);  
}  
</script>  
  
</body>  
</html>  
