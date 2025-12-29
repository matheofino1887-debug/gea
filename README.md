<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Alistamiento Squad</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    
    <style>
        body { background-color: #000; padding: 50px; font-family: sans-serif; }
        
        .requisitos-box { 
            background: #111; 
            border: 1px solid #333; 
            padding: 30px; 
            color: #fff; 
            max-width: 600px; 
            margin: auto; 
            border-top: 4px solid #cc0000; 
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
        } 
        
        .requisitos-box h2 { 
            color: #cc0000; 
            text-transform: uppercase; 
            letter-spacing: 2px; 
            text-align: center;
        } 
        
        .item-req { 
            display: flex; 
            align-items: center; 
            margin-bottom: 15px; 
            border-bottom: 1px solid #222; 
            padding-bottom: 10px; 
        } 
        
        .item-req i { 
            color: #cc0000; 
            margin-right: 15px; 
            font-size: 1.2rem; 
            width: 25px;
            text-align: center;
        } 
        
        .btn-alistarse { 
            background: #cc0000; 
            color: white; 
            padding: 15px 25px; 
            display: block; 
            text-align: center; 
            text-decoration: none; 
            font-weight: bold; 
            margin-top: 20px; 
            transition: 0.3s;
        }

        .btn-alistarse:hover {
            background: #ff0000;
            box-shadow: 0 0 15px #cc0000;
        }
    </style>
</head>
<body>

    <div class="requisitos-box">
        <h2>Requisitos de Alistamiento</h2>
        
        <div class="item-req">
            <i class="fas fa-id-card"></i>
            <span>Ser mayor de 18 años.</span>
        </div>
        
        <div class="item-req">
            <i class="fas fa-headset"></i>
            <span>Disponer de Micrófono y cascos.</span>
        </div>
        
        <div class="item-req">
            <i class="fas fa-gamepad"></i>
            <span>Copia original de Arma 3 + DLCs requeridos.</span>
        </div>
        
        <div class="item-req">
            <i class="fas fa-check-square"></i>
            <span>Aceptar la normativa del grupo.</span>
        </div>
        
        <a href="#" class="btn-alistarse">ENVIAR SOLICITUD</a>
    </div>

</body>
</html>
