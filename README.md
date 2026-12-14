Para AgustinUnaplay8 una ruleta improvisada

<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Ruleta de Perks - Dead by Daylight</title>
  <style>
    body {
      background-color: #121215;
      color: #e4e4e7;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
      padding: 20px;
      box-sizing: border-box;
    }
    .contenedor {
      background-color: #1c1c22;
      border: 2px solid #8b0000;
      border-radius: 16px;
      padding: 25px;
      width: 100%;
      max-width: 850px;
      box-shadow: 0 15px 35px rgba(0, 0, 0, 0.8);
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 25px;
      align-items: center;
    }
    @media (max-width: 720px) {
      .contenedor {
        grid-template-columns: 1fr;
      }
    }
    .seccion-rueda {
      position: relative;
      display: flex;
      justify-content: center;
      align-items: center;
    }
    .puntero {
      position: absolute;
      top: -12px;
      left: 50%;
      transform: translateX(-50%);
      width: 0;
      height: 0;
      border-left: 16px solid transparent;
      border-right: 16px solid transparent;
      border-top: 28px solid #fbbf24;
      filter: drop-shadow(0 3px 5px rgba(0,0,0,0.8));
      z-index: 10;
    }
    canvas {
      max-width: 100%;
      height: auto;
      border-radius: 50%;
      border: 5px solid #27272f;
      box-shadow: 0 0 20px rgba(225, 29, 72, 0.35);
    }
    .seccion-info {
      text-align: center;
    }
    h1 {
      color: #e11d48;
      margin: 0 0 8px 0;
      font-size: 1.6rem;
      text-transform: uppercase;
      letter-spacing: 1px;
    }
    .contador {
      color: #a1a1aa;
      margin-bottom: 18px;
      font-size: 0.95rem;
    }
    .slots {
      display: flex;
      flex-direction: column;
      gap: 10px;
      margin-bottom: 22px;
    }
    .slot {
      background-color: #27272f;
      border-left: 4px solid #e11d48;
      padding: 12px 14px;
      border-radius: 6px;
      font-weight: bold;
      font-size: 1rem;
      text-align: left;
      transition: all 0.25s ease;
    }
    .slot.activo {
      border-left-color: #fbbf24;
      background-color: #322429;
    }
    .botones {
      display: flex;
      gap: 10px;
    }
    button {
      border: none;
      padding: 13px 20px;
      font-size: 1rem;
      font-weight: bold;
      border-radius: 8px;
      cursor: pointer;
      transition: background-color 0.2s, transform 0.1s;
    }
    button:active:not(:disabled) {
      transform: scale(0.98);
    }
    #btnGirar {
      background-color: #be123c;
      color: white;
      flex: 2;
    }
    #btnGirar:hover:not(:disabled) {
      background-color: #e11d48;
    }
    #btnGirar:disabled {
      background-color: #3f3f46;
      color: #71717a;
      cursor: not-allowed;
    }
    #btnReiniciar {
      background-color: #27272f;
      color: #e4e4e7;
      border: 1px solid #52525b;
      flex: 1;
    }
    #btnReiniciar:hover {
      background-color: #3f3f46;
    }
  </style>
</head>
<body>

<div class="contenedor">
  <div class="seccion-rueda">
    <div class="puntero"></div>
    <canvas id="ruedaCanvas" width="360" height="360"></canvas>
  </div>

  <div class="seccion-info">
    <h1>Ruleta de Perks DBD</h1>
    <div class="contador" id="contador">Giros disponibles: 5 de 5</div>

    <div class="slots">
      <div class="slot" id="slot1">Slot 1: ?</div>
      <div class="slot" id="slot2">Slot 2: ?</div>
      <div class="slot" id="slot3">Slot 3: ?</div>
      <div class="slot" id="slot4">Slot 4: ?</div>
    </div>

    <div class="botones">
      <button id="btnGirar" onclick="iniciarGiro()">Girar Ruleta</button>
      <button id="btnReiniciar" onclick="reiniciarRuleta()">Reiniciar</button>
    </div>
  </div>
</div>

<script>
  const perks = [
    "A Mano Descubierta", "Abandonado a tu Suerte", "Adrenalina", "Agilidad",
    "Aguante el Dolor", "Alerta", "Alianza Reprimida", "Arenque Rojo",
    "Arrebato", "As en la Manga", "Autoconservación", "Autocuración",
    "Autodidacta", "Bada, Bada, Bum", "Baila Conmigo", "Bajo Vigilancia",
    "Bendición: Círculo de Curación", "Bendición: Determinación", "Bendición: Exponencial",
    "Bendición: Iluminación", "Bendición: Paso Sombrío", "Bendición: Teoría Oscura",
    "Camaradería", "Cambio de Planes", "Campeón de la Luz", "Cargar a Cuestas",
    "Carne Resbaladiza", "Caza Menor", "Caída Equilibrada", "Chatarrero",
    "Cinco Movimientos Adelante", "Clarividencia", "Compañero de Escena",
    "Competencia Amistosa", "Conexión Empática", "Conocimiento de la Niebla",
    "Conocimientos de Botánica", "Consejos de Papá", "Consuelo", "Contramedida",
    "Convicción", "Corazonada", "Corrección", "Cosechas lo que Siembras",
    "Curación Reactiva", "De Frente", "De La Calle", "De Pies Ligeros",
    "Defensa del Alma", "Déjà Vu", "Demasiado Entusiasta", "Demuestra lo que Vales",
    "Detallista", "Diseñado para Durar", "Distorsión", "Distracción",
    "Dramaturgia", "Echar una Mano", "El Deber de Cuidar", "El Mejor Regalo del Mundo",
    "El Temple del Hombre", "Elegancia", "Empatía", "Endurecida",
    "Energía Potencial", "Enfoque Interno", "Engaño", "Escalofríos",
    "Especialista", "Esperanza", "Esprint", "Espíritu Calmado",
    "Espíritu de Novato", "Estado de Flujo", "Esto No Puede Estar Pasando",
    "Estrella de la Suerte", "Evasión Urbana", "Extraoficialmente", "Exultación",
    "Fajador", "Familia", "Farmacia", "Fecha Límite", "Fijación",
    "Fortaleza en las Sombras", "Fuerza Interior", "Fuga", "Furia de la Valquiria",
    "Ganas de Vivir", "Giro Argumental", "Golpe Decisivo", "Golpe de Suerte",
    "Granada Aturdidora", "Grito de Salvación", "Hasta Terminar con el Último",
    "Hiperconcentración", "Ilusión Reflejada", "Impulso Sangriento",
    "Ingenio Apocalíptico", "Inquebrantable", "Inspiración Bárdica",
    "Instinto de Saqueador", "Interrogatorio", "Invocación: Arañas Tejedoras",
    "Invocación: Cuervos Traicioneros", "Liberación", "Lucha de Poderes",
    "Líder", "Malicia", "Manifiesto Residual", "Me Da Igual",
    "Medidas Desesperadas", "Mejor Juntos", "Mejor que Nuevo", "Mina Cegadora",
    "Mirada Fija", "Momento de Gloria", "Máxima Velocidad", "Nacido para Esto",
    "Nadie Se Queda Atrás", "Niñero", "No Hagas Daño", "Nos Vemos",
    "Notas Fantasma", "Objeto de Obsesión", "Ojos de Belmont", "Oportunidades",
    "Pacto de Sangre", "Percepción Extrasensorial", "Percepción Oscura",
    "Perfil Bajo", "Pericia Técnica", "Personaje Secundario", "Por Cualquier Medio",
    "Por la Gente", "Postratamiento", "Premonición", "Punto y Aparte",
    "Resiliencia", "Respuesta Rápida", "Resurgimiento", "Ruptura",
    "Sabotear", "Segundo Aliento", "Serenidad", "Sistema de Espionaje",
    "Sobreviviremos", "Solidaridad", "Solo Quedo Yo", "Solucionador de Problemas",
    "Subir las Apuestas", "Sujétate", "Superar", "Suéltate", "Te Vemos",
    "Tenacidad", "Tiempo Prestado", "Trabajo en Equipo: Circuito Completo",
    "Trabajo en Equipo: El Poder de Dos", "Trabajo en Equipo: Entereza",
    "Trabajo en Equipo: Lanzamiento", "Trabajo en Equipo: Sigilo Colectivo",
    "Trabajo en Equipo: Tono Gentil", "Trampa Química", "Trauma Compartido",
    "Táctica Rápida", "Un Lugar Para Nosotros", "Unión Obsesiva",
    "Vamos a Vivir para Siempre", "Velocidad Silenciosa", "Vida Itinerante",
    "Vigilia", "Visionario", "Voluntad de Hierro", "Vía Rápida", "Vínculo",
    "¡Despierta!", "¡Uno-Dos-Tres-Cuatro!", "¡Ven Por Mí!", "Ágil",
    "Éxito Arrollador", "Último Enfrentamiento"
  ];

  let girosRestantes = 5;
  let girando = false;
  let anguloActual = 0;
  let segmentos = [];
  let audioCtx = null;

  const canvas = document.getElementById("ruedaCanvas");
  const ctx = canvas.getContext("2d");
  const colores = ["#881337", "#1e1b4b", "#7f1d1d", "#27272a", "#9f1239", "#312e81"];

  function reproducirClic() {
    if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.type = "triangle";
    osc.frequency.setValueAtTime(520, audioCtx.currentTime);
    osc.frequency.exponentialRampToValueAtTime(120, audioCtx.currentTime + 0.04);
    gain.gain.setValueAtTime(0.15, audioCtx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.04);
    osc.connect(gain);
    gain.connect(audioCtx.destination);
    osc.start();
    osc.stop(audioCtx.currentTime + 0.04);
  }

  function reproducirFinal() {
    if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    const notas = [440, 554.37, 659.25];
    notas.forEach((freq, i) => {
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = "sine";
      osc.frequency.setValueAtTime(freq, audioCtx.currentTime + i * 0.08);
      gain.gain.setValueAtTime(0.15, audioCtx.currentTime + i * 0.08);
      gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + i * 0.08 + 0.35);
      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start(audioCtx.currentTime + i * 0.08);
      osc.stop(audioCtx.currentTime + i * 0.08 + 0.35);
    });
  }

  function prepararSegmentos() {
    const copia = [...perks].sort(() => 0.5 - Math.random());
    segmentos = copia.slice(0, 12);
    dibujarRueda();
  }

  function dibujarRueda() {
    const numSegmentos = segmentos.length;
    const arco = (2 * Math.PI) / numSegmentos;
    const radio = canvas.width / 2;

    ctx.clearRect(0, 0, canvas.width, canvas.height);

    for (let i = 0; i < numSegmentos; i++) {
      const anguloInicio = anguloActual + i * arco;
      ctx.beginPath();
      ctx.moveTo(radio, radio);
      ctx.arc(radio, radio, radio - 5, anguloInicio, anguloInicio + arco);
      ctx.fillStyle = colores[i % colores.length];
      ctx.fill();
      ctx.strokeStyle = "#121215";
      ctx.lineWidth = 2;
      ctx.stroke();

      ctx.save();
      ctx.translate(radio, radio);
      ctx.rotate(anguloInicio + arco / 2);
      ctx.textAlign = "right";
      ctx.fillStyle = "#f4f4f5";
      ctx.font = "bold 11px Segoe UI, sans-serif";
      const texto = segmentos[i].length > 18 ? segmentos[i].slice(0, 16) + "…" : segmentos[i];
      ctx.fillText(texto, radio - 16, 4);
      ctx.restore();
    }

    ctx.beginPath();
    ctx.arc(radio, radio, 22, 0, 2 * Math.PI);
    ctx.fillStyle = "#121215";
    ctx.fill();
    ctx.lineWidth = 3;
    ctx.strokeStyle = "#e11d48";
    ctx.stroke();
  }

  function iniciarGiro() {
    if (girando || girosRestantes <= 0) return;

    girando = true;
    document.getElementById("btnGirar").disabled = true;
    document.getElementById("btnGirar").textContent = "Girando...";

    prepararSegmentos();

    const duracion = 3200;
    const inicio = performance.now();
    const anguloInicial = anguloActual;
    const vueltasExtra = (Math.PI * 2) * (6 + Math.random() * 4);
    const arco = (2 * Math.PI) / segmentos.length;
    let ultimoIndice = -1;

    function animar(tiempoActual) {
      const transcurrido = tiempoActual - inicio;
      const progreso = Math.min(transcurrido / duracion, 1);

      const easeOut = 1 - Math.pow(1 - progreso, 3);
      anguloActual = anguloInicial + vueltasExtra * easeOut;

      dibujarRueda();

      const indiceActual = Math.floor(((anguloActual % (2 * Math.PI)) + (2 * Math.PI)) / arco) % segmentos.length;
      if (indiceActual !== ultimoIndice) {
        reproducirClic();
        ultimoIndice = indiceActual;
      }

      if (progreso < 1) {
        requestAnimationFrame(animar);
      } else {
        girando = false;
        reproducirFinal();
        asignarBuildFinal();
      }
    }

    requestAnimationFrame(animar);
  }

  function asignarBuildFinal() {
    const arco = (2 * Math.PI) / segmentos.length;
    const anguloFlecha = (1.5 * Math.PI - (anguloActual % (2 * Math.PI)) + 2 * Math.PI) % (2 * Math.PI);
    const indiceGanador = Math.floor(anguloFlecha / arco) % segmentos.length;
    const primeraPerk = segmentos[indiceGanador];

    const restantes = perks.filter(p => p !== primeraPerk).sort(() => 0.5 - Math.random());
    const build = [primeraPerk, restantes[0], restantes[1], restantes[2]];

    for (let i = 0; i < 4; i++) {
      const el = document.getElementById(`slot${i + 1}`);
      el.textContent = `Slot ${i + 1}: ${build[i]}`;
      el.classList.add("activo");
    }

    girosRestantes--;
    document.getElementById("contador").textContent = `Giros disponibles: ${girosRestantes} de 5`;

    const btn = document.getElementById("btnGirar");
    if (girosRestantes > 0) {
      btn.disabled = false;
      btn.textContent = "Girar de nuevo";
    } else {
      btn.textContent = "Sin giros disponibles";
    }
  }

  function reiniciarRuleta() {
    if (girando) return;
    girosRestantes = 5;
    document.getElementById("contador").textContent = "Giros disponibles: 5 de 5";

    for (let i = 1; i <= 4; i++) {
      const el = document.getElementById(`slot${i}`);
      el.textContent = `Slot ${i}: ?`;
      el.classList.remove("activo");
    }

    const btn = document.getElementById("btnGirar");
    btn.disabled = false;
    btn.textContent = "Girar Ruleta";
    prepararSegmentos();
  }

  prepararSegmentos();
</script>

</body>
</html>
