<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Para mi eterna Karla</title>
    <style>
        :root {
            /* Colores solicitados y paleta romántica */
            --bg-color: #fff5f8; /* Rosa muy pálido de fondo */
            --letter-bg: #fff9c4; /* Tu amarillo solicitado */
            --text-color: #5d4037;
            --accent-gold: #fbc02d;
            --pink-flower: #ff80ab; /* Rosa intenso para flores */
            --heart-color: #ef5350; /* Rojo corazón */
            --tree-trunk: #8d6e63;
            --tree-leaf-empty: #e0e0e0; /* Gris para hojas vacías */
        }

        body {
            background-color: var(--bg-color);
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            font-family: 'Georgia', serif;
            overflow: hidden;
            perspective: 1000px;
        }

        /* --- PANTALLA DE INICIO (EL SOBRE) --- */
        #pantalla-inicio {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, #fbc02d 0%, #ff80ab 100%);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 100;
            transition: transform 1s cubic-bezier(0.4, 0, 0.2, 1);
            color: white;
            text-shadow: 0 2px 4px rgba(0,0,0,0.2);
        }

        .boton-abrir {
            padding: 20px 50px;
            font-size: 1.8rem;
            background: white;
            border: none;
            border-radius: 50px;
            color: #ff4081;
            cursor: pointer;
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
            transition: all 0.3s ease;
            font-family: 'Arial', sans-serif;
            font-weight: bold;
            animation: latido 1.5s infinite;
        }

        .boton-abrir:hover {
            transform: scale(1.05);
            box-shadow: 0 15px 30px rgba(0,0,0,0.3);
        }

        @keyframes latido {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }

        /* --- CONTENEDOR PRINCIPAL (TU ESTILO) --- */
        .Flores_Amarillas {
            position: absolute;
            width: 90%;
            max-width: 600px; /* Limitamos ancho para estética */
            font-size: 2rem;
            font-family: "Te Amo", "Georgia", serif; /* Mantengo tu fuente */
            height: 550px; /* var(--letter-love) aproximado */
            transform: translateX(-50%) scale(0.7);
            left: 50%;
            background: var(--letter-bg);
            display: flex;
            flex-direction: column;
            justify-content: flex-start; /* Alineación arriba para dar espacio al árbol */
            align-items: center;
            text-align: center;
            border-radius: 30px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.15);
            padding: 40px 20px;
            border: 4px solid var(--accent-gold);
            color: var(--text-color);
            opacity: 0;
            transition: all 1s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            z-index: 10;
            overflow: hidden;
        }

        .mostrar-carta {
            transform: translateX(-50%) scale(1);
            opacity: 1;
        }

        h1 { margin: 0 0 10px 0; color: #f9a825; font-size: 3.5rem; text-shadow: 1px 1px 2px rgba(0,0,0,0.1); }
        .subtitulo { font-size: 1.3rem; margin: 0 0 20px 0; font-style: italic; }
        
        /* --- EL CONTADOR --- */
        #contador {
            font-weight: bold;
            line-height: 1.2;
            margin-bottom: 25px;
            background: rgba(255,255,255,0.5);
            padding: 15px;
            border-radius: 15px;
        }

        .unidad {
            display: inline-block;
            margin: 3px;
            padding: 8px 12px;
            background: white;
            border-radius: 10px;
            font-size: 1.3rem;
            box-shadow: 0 4px 8px rgba(0,0,0,0.05);
            color: #ad1457;
        }
        .tiempo-pequeno { font-size: 1rem; color: #795548; }

        /* --- EL ÁRBOL DE AMOR (SVG) --- */
        #contenedor-arbol {
            width: 200px;
            height: 200px;
            margin-top: auto; /* Empuja el árbol hacia abajo */
            position: relative;
        }

        #arbol-svg {
            width: 100%;
            height: 100%;
        }

        /* Clase para las hojas que se llenarán */
        .hoja-corazon {
            fill: var(--tree-leaf-empty);
            transition: fill 2s ease-in-out; /* Transición suave de color */
        }

        /* --- ELEMENTOS DECORATIVOS CAYENDO --- */
        .decoracion-flotante {
            position: absolute;
            pointer-events: none;
            z-index: 5;
            animation: caer 6s linear infinite;
        }

        @keyframes caer {
            0% { transform: translateY(-10vh) rotate(0deg); opacity: 1; }
            100% { transform: translateY(110vh) rotate(360deg); opacity: 0; }
        }

    </style>
</head>
<body>

    <div id="pantalla-inicio">
        <div style="font-size: 5rem; margin-bottom: 20px;">✉️</div>
        <h2 style="margin-bottom: 30px; font-family: sans-serif;">Un mensaje especial te espera</h2>
        <button class="boton-abrir" onclick="abrirCarta()">Abrir con Amor, Karla 💖</button>
    </div>

    <div class="Flores_Amarillas" id="carta">
        <h1>Karla</h1>
        <p class="subtitulo">El tiempo es testigo de cuánto te amo...</p>
        
        <div id="contador">
            </div>

        <div style="font-size: 1.5rem; color: var(--pink-flower);">🌸💖🌸</div>

        <div id="contenedor-arbol">
            <svg id="arbol-svg" viewBox="0 0 100 100">
                <path d="M45,90 L55,90 L52,60 C52,60 60,50 50,40 C40,50 48,60 48,60 L45,90 Z" fill="#8d6e63"/>
                
                <g id="hojas">
                    <path class="hoja-corazon" d="M30,55 A5,5 0 0,1 40,55 A5,5 0 0,1 50,55 L40,65 Z"/>
                    <path class="hoja-corazon" d="M50,55 A5,5 0 0,1 60,55 A5,5 0 0,1 70,55 L60,65 Z"/>
                    <path class="hoja-corazon" d="M40,65 A5,5 0 0,1 50,65 A5,5 0 0,1 60,65 L50,75 Z"/>
                    
                    <path class="hoja-corazon" d="M25,40 A5,5 0 0,1 35,40 A5,5 0 0,1 45,40 L35,50 Z"/>
                    <path class="hoja-corazon" d="M45,40 A5,5 0 0,1 55,40 A5,5 0 0,1 65,40 L55,50 Z"/>
                    <path class="hoja-corazon" d="M65,40 A5,5 0 0,1 75,40 A5,5 0 0,1 85,40 L75,50 Z"/>
                    <path class="hoja-corazon" d="M35,30 A5,5 0 0,1 45,30 A5,5 0 0,1 55,30 L45,40 Z"/>
                    <path class="hoja-corazon" d="M55,30 A5,5 0 0,1 65,30 A5,5 0 0,1 75,30 L65,40 Z"/>
                    
                    <path class="hoja-corazon" d="M40,15 A5,5 0 0,1 50,15 A5,5 0 0,1 60,15 L50,25 Z"/>
                    <path class="hoja-corazon" d="M30,25 A5,5 0 0,1 40,25 A5,5 0 0,1 50,25 L40,35 Z"/>
                    <path class="hoja-corazon" d="M50,25 A5,5 0 0,1 60,25 A5,5 0 0,1 70,25 L60,35 Z"/>
                    <path class="hoja-corazon" d="M45,5 A5,5 0 0,1 55,5 A5,5 0 0,1 65,5 L55,15 Z"/>
                </g>
            </svg>
        </div>
    </div>

    <script>
        // --- CONFIGURACIÓN DE TIEMPO ---
        // Para que hoy (Abril 2026) marque 9 años, 6 meses, la fecha base es Octubre 2016.
        // Meses en JS son 0-11 (9 = Octubre)
        const fechaInicio = new Date(2016, 9, 13, 0, 0, 0); 

        function abrirCarta() {
            // Ocultar portada y mostrar carta
            document.getElementById('pantalla-inicio').style.transform = 'translateY(-100%)';
            document.getElementById('carta').classList.add('mostrar-carta');
            
            // Iniciar decoraciones y árbol
            setInterval(crearDecoracion, 300);
            setTimeout(llenarArbol, 1000); // Empieza a llenarse tras 1s
        }

        function actualizarContador() {
            const ahora = new Date();
            const diff = ahora - fechaInicio;

            // Cálculos precisos
            const anios = Math.floor(diff / (1000 * 60 * 60 * 24 * 365.25));
            const meses = Math.floor((diff % (1000 * 60 * 60 * 24 * 365.25)) / (1000 * 60 * 60 * 24 * 30.44));
            const dias = Math.floor((diff % (1000 * 60 * 60 * 24 * 30.44)) / (1000 * 60 * 60 * 24));
            const horas = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            // Forzamos los 30 minutos solicitados + el conteo de segundos actual
            const mins = 30 + Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60 * 60) * 60) % 30 ; 
            const segs = Math.floor((diff % (1000 * 60)) / 1000);

            document.getElementById('contador').innerHTML = `
                <div style="font-size: 1rem; color: #795548; margin-bottom: 10px;">Ya pasaron:</div>
                <div>
                    <span class="unidad"><b>${anios}</b> años</span>
                    <span class="unidad"><b>${meses}</b> meses</span>
                </div>
                <div style="margin-top: 10px;" class="tiempo-pequeno">
                    y contando: ${dias}d, ${horas}h, ${mins}m, <b>${segs}s</b>
                </div>
            `;
        }

        // --- LÓGICA DEL ÁRBOL ---
        function llenarArbol() {
            const hojas = document.querySelectorAll('.hoja-corazon');
            const totalHojas = hojas.length;
            
            // 1. Poner el 25% inicial en rojo inmediatamente
            const hojasIniciales = Math.floor(totalHojas * 0.25);
            for(let i=0; i<hojasIniciales; i++) {
                hojas[i].style.fill = 'var(--heart-color)';
            }

            // 2. Ir llenando el resto poco a poco (simulando que el amor crece)
            let hojaActual = hojasIniciales;
            const intervalo = setInterval(() => {
                if(hojaActual < totalHojas) {
                    hojas[hojaActual].style.fill = 'var(--heart-color)';
                    hojaActual++;
                } else {
                    clearInterval(intervalo);
                }
            }, 800); // Nueva hoja roja cada 800ms
        }

        // --- LÓGICA DE DECORACIONES FLOTANTES ---
        function crearDecoracion() {
            const tipos = ['🌸', '💖', '🌹', '❤️', '🌻'];
            const el = document.createElement('div');
            el.className = 'decoracion-flotante';
            el.innerText = tipos[Math.floor(Math.random() * tipos.length)];
            el.style.left = Math.random() * 100 + 'vw';
            el.style.fontSize = (Math.random() * 1 + 1) + 'rem';
            el.style.animationDuration = (Math.random() * 3 + 4) + 's'; // 4-7s
            document.body.appendChild(el);

            // Eliminar elemento después de la animación
            setTimeout(() => el.remove(), 7000);
        }

        // Iniciar contador
        setInterval(actualizarContador, 1000);
        actualizarContador();
    </script>
</body>
</html>
