<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>HERA System Pro - Control Local</title>
    <style>
        :root { --amber-gold: #d9a441; --bg-dark: #14100c; --text: #f5ead2; }
        body { font-family: 'Segoe UI', sans-serif; background-color: var(--bg-dark); color: var(--text); margin: 0; display: flex; flex-direction: column; justify-content: center; min-height: 100vh; padding: 20px 50px; box-sizing: border-box; }
        
        .top-header {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            font-size: 1.8rem;
            font-weight: 800;
            letter-spacing: 2px;
            color: var(--amber-gold);
            margin-bottom: 20px;
            border-bottom: 2px solid var(--amber-gold);
            padding-bottom: 10px;
            width: 100%;
        }

        .main-container { display: flex; align-items: flex-start; justify-content: center; gap: 80px; width: 100%; }
        
        .logo-box { flex: 0 0 250px; text-align: left; border-bottom: 2px solid var(--amber-gold); padding-bottom: 15px; }
        
        .brand-title {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            font-size: 2.2rem;
            font-weight: 800;
            letter-spacing: 2px;
            background: linear-gradient(135deg, #fff 20%, var(--amber-gold) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            text-shadow: 0 2px 10px rgba(217, 164, 65, 0.3);
            margin: 0;
            line-height: 1.1;
        }

        .panel { 
            flex: 0 0 650px;
            background: #1a150d; 
            border: 2px solid var(--amber-gold); 
            padding: 30px; 
            border-radius: 20px; 
            text-align: center; 
            box-sizing: border-box;
        }
        
        h1 { color: var(--amber-gold); margin-top: 0; border-bottom: 1px solid var(--amber-gold); padding-bottom: 15px; font-size: 1.6rem; }
        
        .switch-container { background: #14100c; padding: 15px; border-radius: 12px; border: 1px solid var(--amber-gold); margin-bottom: 20px; display: flex; align-items: center; justify-content: space-around; }
        .switch { position: relative; display: inline-block; width: 60px; height: 34px; }
        .switch input { opacity: 0; width: 0; height: 0; }
        .slider { position: absolute; cursor: pointer; top: 0; left: 0; right: 0; bottom: 0; background-color: #555; transition: .4s; border-radius: 34px; }
        .slider:before { position: absolute; content: ""; height: 26px; width: 26px; left: 4px; bottom: 4px; background-color: white; transition: .4s; border-radius: 50%; }
        input:checked + .slider { background-color: var(--amber-gold); }
        input:checked + .slider:before { transform: translateX(26px); }

        .control-section { display: none; margin-top: 15px; border-top: 1px dashed var(--amber-gold); padding-top: 15px; }
        .section-title { font-size: 1rem; color: var(--amber-gold); margin-bottom: 10px; font-weight: bold; letter-spacing: 1px; }
        
        .btn-gold { background: var(--amber-gold); color: #000; padding: 12px 20px; border-radius: 8px; border: none; cursor: pointer; font-weight: bold; margin: 5px; font-size: 1rem; transition: 0.2s; width: 110px; }
        .btn-gold:active { background: #fff; transform: scale(0.95); }
        .btn-stop { background: #c0392b; color: #fff; padding: 12px 20px; border-radius: 8px; border: none; cursor: pointer; font-weight: bold; margin: 5px; font-size: 1rem; width: 110px; }
    </style>
</head>
<body>

    <div class="top-header">HERA-APP (LOCAL)</div>

    <div class="main-container">
        <div class="logo-box">
            <h2 class="brand-title">BRIGHT<br>MINDS</h2>
        </div>

        <div class="panel">
            <h1>PANEL DE CONTROL DE HERA</h1>
            
            <div class="switch-container">
                <span style="font-size: 1.1rem; font-weight: bold;">MODO: <span id="lblModo" style="color: #ff5252;">AUTOMÁTICO</span></span>
                <label class="switch">
                    <input type="checkbox" id="modoSwitch" onchange="toggleModo(this)">
                    <span class="slider"></span>
                </label>
            </div>

            <div id="panelManual" class="control-section">
                <div class="section-title">CONTROL DE RUEDAS</div>
                <div>
                    <button class="btn-gold" onclick="enviarComando('W')">AVANZAR</button><br>
                    <button class="btn-gold" onclick="enviarComando('A')">IZQ</button>
                    <button class="btn-stop" onclick="enviarComando('S')">DETENER</button>
                    <button class="btn-gold" onclick="enviarComando('D')">DER</button><br>
                    <button class="btn-gold" onclick="enviarComando('X')">RETROCEDER</button>
                </div>

                <div class="section-title" style="margin-top: 20px;">CONTROL DEL BRAZO (SERVOS)</div>
                <div>
                    <button class="btn-gold" onclick="enviarComando('U')">SUBIR</button>
                    <button class="btn-gold" onclick="enviarComando('J')">BAJAR</button><br>
                    <button class="btn-gold" onclick="enviarComando('O')">ABRIR</button>
                    <button class="btn-gold" onclick="enviarComando('C')">CERRAR</button>
                </div>
            </div>
        </div>
    </div>

    <script>
        function toggleModo(element) {
            let val = element.checked ? 1 : 0;
            let lbl = document.getElementById("lblModo");
            lbl.innerText = element.checked ? "MANUAL" : "AUTOMÁTICO";
            lbl.style.color = element.checked ? "var(--amber-gold)" : "#ff5252";
            
            document.getElementById("panelManual").style.display = element.checked ? "block" : "none";
            
            fetch('/setModo?val=' + val);
        }

        function enviarComando(cmd) {
            fetch('/cmd?action=' + cmd);
        }
    </script>
</body>
</html>
