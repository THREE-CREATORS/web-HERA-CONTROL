<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>HERA System Pro - Control</title>
    <style>
        :root { --amber-gold: #d9a441; --bg-dark: #14100c; --text: #f5ead2; }
        body { font-family: 'Segoe UI', sans-serif; background-color: var(--bg-dark); color: var(--text); margin: 0; display: flex; flex-direction: column; align-items: center; min-height: 100vh; padding: 20px; }
        
        .top-header { font-size: 1.8rem; font-weight: 800; letter-spacing: 2px; color: var(--amber-gold); margin-bottom: 20px; border-bottom: 2px solid var(--amber-gold); padding-bottom: 10px; width: 100%; text-align: center; }

        .panel { 
            background: #1a150d; 
            border: 2px solid var(--amber-gold); 
            padding: 30px; 
            border-radius: 20px; 
            width: 100%;
            max-width: 600px;
            text-align: center;
        }
        
        h1 { color: var(--amber-gold); margin-top: 0; border-bottom: 1px solid var(--amber-gold); padding-bottom: 15px; font-size: 1.4rem; }
        
        .switch-container { background: #14100c; padding: 15px; border-radius: 12px; border: 1px solid var(--amber-gold); margin-bottom: 20px; display: flex; align-items: center; justify-content: space-around; }
        
        /* Interruptor */
        .switch { position: relative; display: inline-block; width: 60px; height: 34px; }
        .switch input { opacity: 0; width: 0; height: 0; }
        .slider { position: absolute; cursor: pointer; top: 0; left: 0; right: 0; bottom: 0; background-color: #555; transition: .4s; border-radius: 34px; }
        .slider:before { position: absolute; content: ""; height: 26px; width: 26px; left: 4px; bottom: 4px; background-color: white; transition: .4s; border-radius: 50%; }
        input:checked + .slider { background-color: var(--amber-gold); }
        input:checked + .slider:before { transform: translateX(26px); }

        .control-section { display: none; margin-top: 15px; }
        .group { border: 1px solid rgba(217,164,65,0.3); padding: 15px; border-radius: 15px; margin-bottom: 20px; }
        .section-title { font-size: 1rem; color: var(--amber-gold); margin-bottom: 10px; font-weight: bold; }
        
        .btn-gold { background: var(--amber-gold); color: #000; padding: 12px 18px; border-radius: 8px; border: none; cursor: pointer; font-weight: bold; margin: 5px; font-size: 0.9rem; width: 90px; }
        .btn-stop { background: #c0392b; color: #fff; padding: 12px 18px; border-radius: 8px; border: none; cursor: pointer; font-weight: bold; margin: 5px; font-size: 0.9rem; width: 90px; }
        .btn-gold:active { background: #fff; transform: scale(0.95); }
    </style>
</head>
<body>

    <div class="top-header">HERA-APP</div>

    <div class="panel">
        <h1>PANEL DE CONTROL</h1>
        
        <div class="switch-container">
            <span style="font-size: 1.1rem; font-weight: bold;">MODO: <span id="lblModo" style="color: #ff5252;">AUTOMÁTICO</span></span>
            <label class="switch">
                <input type="checkbox" id="modoSwitch" onchange="toggleModo(this)">
                <span class="slider"></span>
            </label>
        </div>

        <div id="panelManual" class="control-section">
            <!-- Sección Ruedas -->
            <div class="group">
                <div class="section-title">RUEDAS</div>
                <button class="btn-gold" onclick="enviarComando('W')">AVANZAR</button><br>
                <button class="btn-gold" onclick="enviarComando('A')">IZQ</button>
                <button class="btn-stop" onclick="enviarComando('S')">PARAR</button>
                <button class="btn-gold" onclick="enviarComando('D')">DER</button><br>
                <button class="btn-gold" onclick="enviarComando('X')">RETROCEDER</button>
            </div>

            <!-- Sección Brazo -->
            <div class="group">
                <div class="section-title">BRAZO ROBÓTICO</div>
                <div style="margin-bottom: 10px;">
                    <span style="font-size: 0.8rem;">SERVO 1:</span>
                    <button class="btn-gold" onclick="enviarComando('Q')">▲</button>
                    <button class="btn-gold" onclick="enviarComando('A')">▼</button>
                </div>
                <div style="margin-bottom: 10px;">
                    <span style="font-size: 0.8rem;">SERVO 2:</span>
                    <button class="btn-gold" onclick="enviarComando('W')">▲</button>
                    <button class="btn-gold" onclick="enviarComando('S')">▼</button>
                </div>
                <div>
                    <span style="font-size: 0.8rem;">SERVO 3:</span>
                    <button class="btn-gold" onclick="enviarComando('E')">▲</button>
                    <button class="btn-gold" onclick="enviarComando('D')">▼</button>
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
        function enviarComando(cmd) { fetch('/cmd?action=' + cmd); }
    </script>
</body>
</html>
