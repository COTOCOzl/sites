<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Meu Site Simples</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f4f7f6;
            color: #333;
            line-height: 1.6;
        }

        header {
            background-color: #000000;
            color: white;
            padding: 20px 0;
            text-align: center;
            font-family: Cambria, Cochin, Georgia, Times, 'Times New Roman', serif;
            border-radius: 20px;
            margin: 10px;
        }

        header h1 {
            font-size: 2.5rem;
            margin-bottom: 5px;
        }

        header p {
            font-size: 1.1rem;
            opacity: 0.8;
        }

        main {
            max-width: 800px;
            margin: 40px auto;
            padding: 0 20px;
        }

        .card {
            background: white;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            margin-bottom: 20px;
            text-align: center; /* Centraliza o conteúdo dentro do card */
        }

        h2 {
            color: #2c3e50;
            margin-bottom: 15px;
            border-bottom: 2px solid #ecf0f1;
            padding-bottom: 5px;
            text-align: left;
        }

        p {
            margin-bottom: 15px;
            text-align: left;
        }

        /* CONTAINER PARA IMAGENS LADO A LADO */
        .image-container {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-bottom: 20px;
            flex-wrap: wrap; /* Garante que em telas pequenas elas empilhem */
        }

        .image-container img {
            max-width: 48%; /* Garante que duas caibam lado a lado */
            height: auto;
            border-radius: 5px;
        }

        /* BOTÃO CENTRALIZADO */
        .btn-container {
            text-align: center;
            margin-top: 20px;
        }

        .btn {
            display: inline-block;
            background-color: #3498db;
            color: white;
            padding: 15px 30px;
            text-decoration: none;
            border-radius: 5px;
            transition: background 0.3s;
            font-weight: bold;
        }

        .btn:hover {
            background-color: #2980b9;
        }

        footer {
            text-align: center;
            padding: 20px 0;
            margin-top: 40px;
            font-size: 0.9rem;
            color: #7f8c8d;
            border-top: 1px solid #e2e8f0;
        }
    </style>
</head>
<body>

    <header>
        <h1>vitiligo tem cura?</h1>
       
    </header>

    <main>
        <section class="card">
            <h2>Vitiligo: Saiba mais</h2>
            <p>O vitiligo é uma doença autoimune e não contagiosa que causa a perda gradual da pigmentação da pele, resultando no surgimento de manchas brancas. 
                A condição ocorre porque o sistema imunológico ataca e destrói os melanócitos, as células responsáveis por produzir a melanina.</p>
            
            <div class="image-container">
                <img src="img.jpg" alt="Foto original">
                <img src="Gemini_Generated_Image_tx96khtx96khtx96.png" alt="Foto com vitiligo">
            </div>
        </section>

        <section class="card">
            <h2>Remédio para Vitiligo e Cura</h2>
            <p>Atualmente, a medicina afirma que <strong>o vitiligo não tem uma cura definitiva</strong>, mas existem diversos tratamentos eficazes que podem controlar a doença e repigmentar as manchas.</p>
            <p>Os tratamentos incluem o uso de pomadas à base de corticoides, imunomoduladores tópicos, fototerapia (exposição controlada à luz UV) e, em alguns casos específicos, procedimentos cirúrgicos de transplante de melanócitos.</p>
            
            <div class="image-container">
                <img src="Gemini_Generated_Image_2fl3si2fl3si2fl3.png" alt="Tratamento" style="max-width: 80%;">
            </div>

            <div class="btn-container">
                <a href="https://www.sbd.org.br/doencas/vitiligo/" target="_blank" class="btn">Saiba mais sobre tratamentos</a>
            </div>
        </section>

    </main>

    <footer>
        <p>&copy; 2026 Meu Site. Todos os direitos reservados.</p>
    </footer>

</body>
</html>
