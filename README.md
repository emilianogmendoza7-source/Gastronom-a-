# Gastronom-a-
Código de menú de muestra Gastronómica 
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Gastronomía Italiana</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background: #f6f6f6;
            text-align: center;
        }
        header {
            padding: 30px;
            background: #ffffff;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        h1 {
            font-size: 24px;
        }
        .section {
            padding: 20px;
        }
        .card {
            width: 90%;
            max-width: 500px;
            background: white;
            padding: 20px;
            margin: 10px auto;
            border-radius: 12px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }
        button {
            padding: 12px 20px;
            background: #d62828;
            color: white;
            border: none;
            border-radius: 10px;
            font-size: 16px;
            cursor: pointer;
            margin-top: 15px;
        }
        button:hover {
            background: #a61e1e;
        }
        #menu {
            display: none;
        }
    </style>
</head>
<body>
    <header>
        <h1>🍝 Presentación Gastronómica Italiana 🇮🇹</h1>
    </header>

    <div id="inicio" class="section">
        <div class="card">
            <h2>Muestra Gastronómica Italiana</h2>
            <p><strong>Grupo BGT5</strong></p>
            <h3>Integrantes</h3>
            <p>
                Emiliano Gonzalez Mendoza<br>
                Cristian Perez Tafolla<br>
                Natanael Lazcano Gonzalez<br>
                Edgar de Jesus Castillo Gonzalez<br>
                America Renata Gonzalez Resendiz<br>
                Daniela Espindola Ochoa
            </p>
            <button onclick="mostrarMenu()">Entrar al Menú</button>
        </div>
    </div>

    <div id="menu" class="section">
        <div class="card">
            <h2>🍕 Regiones y Platillos de Italia</h2>

            <p><strong>SUR DE ITALIA</strong><br>
            → Pizza Napolitana 🍕<br>
            Masa delgada, tomate, mozzarella fresca y albahaca.
            </p>

            <p><strong>CENTRO DE ITALIA</strong><br>
            → Pasta Carbonara 🍝<br>
            Pasta al dente con huevo, pecorino y panceta.
            </p>

            <p><strong>NORTE DE ITALIA</strong><br>
            → Panna Cotta 🍮<br>
            Postre de chocolate delicioso.<br>
            Crema dulce de chocolate
            </p>

            <button onclick="volverInicio()">Volver al Inicio</button>
        </div>
    </div>
    </div>

    <script>
        function mostrarMenu() {
            document.getElementById("inicio").style.display = "none";
            document.getElementById("menu").style.display = "block";
        }
        function volverInicio() {
            document.getElementById("menu").style.display = "none";
            document.getElementById("inicio").style.display = "block";
        }
    </script>
</body>
</html>
