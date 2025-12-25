# Happy-Navidad-Amada-Val
Este es un pequeño detalle para la chica que me devolvió la fé en el amor... ¡Eres tú! Mi amada Val... &lt;3
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Valentina, sin prisa</title>

<style>
body {
    background: linear-gradient(160deg, #0b1d26, #1c2e3a, #2b3e4a);
    font-family: 'Georgia', serif;
    color: #f2f2f2;
    margin: 0;
    padding: 0;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
}

.poem {
    background: rgba(0, 0, 0, 0.45);
    padding: 35px 25px;
    border-radius: 18px;
    max-width: 90%;
    text-align: center;
    box-shadow: 0 0 30px rgba(255,255,255,0.08);
}

h1 {
    font-weight: normal;
    font-size: 1.8em;
    margin-bottom: 20px;
}

p {
    line-height: 1.8;
    font-size: 1.05em;
    white-space: pre-line;
}

button {
    margin-top: 30px;
    padding: 12px 30px;
    border: none;
    border-radius: 25px;
    background: #f2f2f2;
    color: #1c2e3a;
    font-size: 1em;
    cursor: pointer;
}

#hidden {
    margin-top: 22px;
    display: none;
    font-style: italic;
    opacity: 0.9;
}

/* Ajustes para pantallas pequeñas */
@media (max-width: 480px) {
    h1 {
        font-size: 1.6em;
    }
    p {
        font-size: 1em;
    }
}
</style>
</head>

<body>

<div class="poem">
<h1>Valentina, sin prisa</h1>

<p>
Valentina,

Hay personas que no llegan haciendo ruido,
llegan haciendo espacio.

No sé decir todo lo que siento sin torpeza,
pero sí sé quedarme,
escuchar,
y cuidar lo que aún no tiene nombre.

No te escribo para que respondas,
sino para que sepas
que hay alguien pensando en ti
con calma,
con respeto,
y con una ternura que no apura nada.

Si un día quieres hablar,
aquí estoy.
Y si no,
también.
</p>

<button onclick="mostrar()">Lee solo si te nace</button>

<div id="hidden">
Me gustas de una forma tranquila,<br>
de esas que no duelen<br>
y no se van.
</div>
</div>

<script>
function mostrar() {
    document.getElementById("hidden").style.display = "block";
}
</script>

</body>
</html>
