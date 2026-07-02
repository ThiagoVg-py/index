<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FAMPARTEC</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, Helvetica, sans-serif;
            background: linear-gradient(135deg, #003366, #0066cc);
            color: white;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .container {
            text-align: center;
            background: rgba(255,255,255,0.12);
            padding: 50px;
            border-radius: 15px;
            box-shadow: 0 0 20px rgba(0,0,0,0.3);
        }

        h1 {
            font-size: 60px;
            margin-bottom: 20px;
            letter-spacing: 3px;
        }

        p {
            font-size: 22px;
            margin-bottom: 30px;
        }

        button {
            background: white;
            color: #003366;
            border: none;
            padding: 15px 30px;
            border-radius: 8px;
            font-size: 18px;
            cursor: pointer;
            transition: 0.3s;
        }

        button:hover {
            background: #d9ecff;
            transform: scale(1.05);
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>FAMPARTEC</h1>
        <p>Bem-vindo ao site da FAMPARTEC.</p>

        <button onclick="mensagem()">
            Entrar
        </button>
    </div>

    <script>
        function mensagem() {
            alert("Bem-vindo à FAMPARTEC!");
        }
    </script>

</body>
</html>
