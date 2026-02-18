# soluciona-tus-errores-gaming
esta pagina esta pensada para solucionar los errores gaming mas comunes es los juegos mas populares 
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SolucionaTusErroresGaming.com</title>
<script src="https://cdn.tailwindcss.com"></script>
<link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=Roboto:wght@400;700&display=swap" rel="stylesheet">
<style>
  body { font-family: 'Roboto', sans-serif; }
  h1,h2,h3 { font-family: 'Press Start 2P', cursive; }
  .toast {
    position: fixed;
    bottom: 2rem;
    right: 2rem;
    background: #10b981;
    color: white;
    padding: 1rem 1.5rem;
    border-radius: 0.5rem;
    font-weight: bold;
    box-shadow: 0 4px 12px rgba(0,0,0,0.4);
    opacity: 0;
    transform: translateY(20px);
    transition: all 0.3s ease;
  }
  .toast.show { opacity: 1; transform: translateY(0); }
</style>
</head>
<body class="bg-gray-900 text-gray-100 min-h-screen">

<header class="bg-gradient-to-r from-purple-700 to-pink-600 p-6 shadow-lg">
  <h1 class="text-3xl md:text-5xl text-center mb-2">🎮 SolucionaTusErroresGaming.com</h1>
  <p class="text-center text-gray-200 md:text-lg">Soluciones rápidas y claras para tus errores en videojuegos</p>
</header>

<main class="p-4 md:p-10 max-w-6xl mx-auto">
  <div class="flex flex-col md:flex-row justify-between items-center mb-4 gap-2">
    <input type="text" id="search" placeholder="🔍 Busca tu error..." class="w-full md:w-1/2 p-2 rounded text-gray-900" />
    <select id="filterGame" class="p-2 rounded text-gray-900">
      <option value="all">Todos los juegos</option>
      <option value="Fortnite">Fortnite</option>
      <option value="Minecraft">Minecraft</option>
      <option value="Valorant">Valorant</option>
      <option value="Warzone">Warzone</option>
      <option value="EA FC">EA Sports FC</option>
    </select>
    <button id="exportBtn" class="bg-green-600 hover:bg-green-500 text-white p-2 rounded">💾 Exportar datos</button>
    <input type="file" id="importFile" class="text-gray-900 p-2 rounded" />
  </div>

  <p id="errorCount" class="text-gray-300 mb-4"></p>

  <div id="errorsContainer" class="grid grid-cols-1 md:grid-cols-2 gap-4">
    <!-- Errores se renderizan aquí -->
  </div>
</main>

<footer class="bg-gray-800 text-gray-300 text-center p-6 mt-10">
  <p>© 2026 SolucionaTusErroresGaming.com | Todos los derechos reservados</p>
</footer>

<div id="toast" class="toast"></div>

<script>
// Datos iniciales
let errores = JSON.parse(localStorage.getItem('errores')) || [
  { juego: "Fortnite", titulo: "Fortnite se queda en pantalla de carga en PC", descripcion: "El juego no pasa del splash screen inicial.", causas: "Drivers desactualizados, archivos corruptos, antivirus bloqueando.", solucion: ["Actualiza drivers de tarjeta gráfica.","Verifica integridad de archivos desde Epic Games Launcher.","Desactiva temporalmente antivirus / firewall y prueba."], alternativa: ["Reinstala Fortnite."], prevencion: "Mantén drivers y launcher actualizados.", faq: ["Fortnite pantalla negra PC","Fortnite carga infinita solución"] },
  { juego: "Fortnite", titulo: "Fortnite crashea al iniciar en PS5/Xbox Series", descripcion: "El juego se cierra al abrir en consola.", causas: "Cache corrupta, actualización incompleta, errores temporales.", solucion: ["Reinicia la consola.","Borra cache de la consola (apaga y desconecta 2 min).","Actualiza Fortnite y la consola."], alternativa: ["Reinstala el juego en la consola."], prevencion: "Mantén espacio libre suficiente y actualizaciones al día.", faq: [] },
  { juego: "Minecraft", titulo: "Minecraft se cierra solo al abrir mundo", descripcion: "El juego se cierra inesperadamente al cargar un mundo.", causas: "Mods incompatibles o memoria insuficiente.", solucion: ["Ejecuta sin mods.","Aumenta RAM asignada desde launcher.","Reinstala Java actualizado."], alternativa: [], prevencion: "Haz backups frecuentes y actualiza mods.", faq: [] },
  { juego: "Valorant", titulo: "Error 0 / 1: no conecta al servidor", descripcion: "Valorant no conecta a los servidores.", causas: "Problemas de firewall, router o estado de servidores.", solucion: ["Reinicia Riot Client.","Configura firewall para permitir Valorant.","Reinicia router.","Verifica servidores en status.riotgames.com."], alternativa: [], prevencion: "Mantén firewall configurado correctamente.", faq: [] },
  { juego: "Warzone", titulo: "Warzone se cierra solo en mitad de partida", descripcion: "El juego se cierra inesperadamente durante la partida.", causas: "Archivos corruptos, drivers desactualizados, efectos gráficos intensivos.", solucion: ["Verifica integridad de archivos.","Actualiza drivers GPU.","Reduce gráficos y efectos de ray tracing."], alternativa: [], prevencion: "Actualiza drivers y evita overclocking extremo.", faq: [] },
  { juego: "EA FC", titulo: "EA Sports FC 24 DirectX Function Failed error", descripcion: "El juego no arranca y muestra error de DirectX.", causas: "DirectX desactualizado, drivers GPU antiguos.", solucion: ["Actualiza DirectX y drivers GPU.","Ejecuta juego como administrador.","Baja calidad gráfica."], alternativa: [], prevencion: "Mantén DirectX y drivers actualizados.", faq: [] }
];

// Guardar en localStorage
function saveData() {
  localStorage.setItem('errores', JSON.stringify(errores));
}

// Mostrar toast
function showToast(message, color = '#10b981') {
  const toast = document.getElementById('toast');
  toast.textContent = message;
  toast.style.background = color;
  toast.classList.add('show');
  setTimeout(() => toast.classList.remove('show'), 3000);
}

// Renderizar errores
function renderErrors(list) {
  const container = document.getElementById('errorsContainer');
  container.innerHTML = '';
  list.forEach(err => {
    const div = document.createElement('div');
    div.className = "bg-gray-800 p-4 rounded shadow hover:shadow-lg transition duration-300";
    div.innerHTML = `
      <h2 class="text-xl font-bold mb-2 flex items-center gap-2">${getGameIcon(err.juego)} ${err.juego} - ${err.titulo}</h2>
      <p class="mb-2"><strong>Descripción:</strong> ${err.descripcion}</p>
      <p class="mb-2"><strong>Causas:</strong> ${err.causas}</p>
      <details class="mb-2 p-2 bg-gray-700 rounded">
        <summary class="cursor-pointer font-semibold">Solución principal 🛠️</summary>
        <ul class="list-disc ml-5 mt-2">${err.solucion.map(s => `<li>${s}</li>`).join('')}</ul>
      </details>
      ${err.alternativa.length ? `<details class="mb-2 p-2 bg-gray-700 rounded">
        <summary class="cursor-pointer font-semibold">Solución alternativa 🔧</summary>
        <ul class="list-disc ml-5 mt-2">${err.alternativa.map(s => `<li>${s}</li>`).join('')}</ul>
      </details>` : ''}
      <p class="mb-2"><strong>Prevención:</strong> ${err.prevencion}</p>
      ${err.faq.length ? `<p><strong>FAQ / Keywords:</strong> ${err.faq.join(', ')}</p>` : ''}
    `;
    container.appendChild(div);
  });

  // Mostrar contador
  document.getElementById('errorCount').textContent = `Mostrando ${list.length} de ${errores.length} errores`;
}

// Iconos de juego
function getGameIcon(game) {
  const icons = {
    "Fortnite": "🟦",
    "Minecraft": "🟩",
    "Valorant": "🟥",
    "Warzone": "🟪",
    "EA FC": "🟨"
  };
  return icons[game] || "🎮";
}

// Filtrado
function filterErrors() {
  const query = document.getElementById('search').value.toLowerCase();
  const gameFilter = document.getElementById('filterGame').value;
  const filtered = errores.filter(err =>
    (gameFilter === 'all' || err.juego === gameFilter) &&
    (err.titulo.toLowerCase().includes(query) ||
     err.descripcion.toLowerCase().includes(query) ||
     err.faq.some(f => f.toLowerCase().includes(query)))
  );
  renderErrors(filtered);
}

// Eventos
document.getElementById('search').addEventListener('input', filterErrors);
document.getElementById('filterGame').addEventListener('change', filterErrors);

// Exportar
document.getElementById('exportBtn').addEventListener('click', () => {
  const dataStr = JSON.stringify(errores, null, 2);
  const blob = new Blob([dataStr], { type: "application/json" });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = "errores_gaming.json";
  a.click();
  URL.revokeObjectURL(url);
  showToast('✅ Datos exportados correctamente');
});

// Importar
document.getElementById('importFile').addEventListener('change', e => {
  const file = e.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = evt => {
    try {
      const imported = JSON.parse(evt.target.result);
      if (!Array.isArray(imported)) throw 'Formato incorrecto';
      errores = imported;
      saveData();
      filterErrors();
      showToast('✅ Datos importados correctamente');
    } catch(err) {
      showToast('❌ Error al importar JSON', '#ef4444');
      console.error(err);
    }
  };
  reader.readAsText(file);
});

// Render inicial
filterErrors();
</script>

</body>
</html>
