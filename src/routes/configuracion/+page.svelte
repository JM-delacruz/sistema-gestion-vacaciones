<script>
  let configuracion = {
    diasVacacionesAnuales: 30,
    diasFestivos: 18,
    emailNotificaciones: true,
    requiereAprobacion: true,
    diasAnticipoMinimo: 15
  };

  function guardarConfiguracion() {
    alert("✅ Configuración guardada correctamente por José Manuel de la Cruz");
  }
</script>

<main>
  <h1>⚙️ Configuración del Sistema</h1>
  
  <div class="actions">
    <a href="/" class="btn-secondary">🏠 Volver al Menú Principal</a>
  </div>

  <div class="config-sections">
    <section class="config-card">
      <h2>📋 Configuración de Vacaciones</h2>
      
      <div class="config-item">
        <label>Días de vacaciones anuales:</label>
        <input type="number" bind:value={configuracion.diasVacacionesAnuales} min="15" max="40">
      </div>
      
      <div class="config-item">
        <label>Días festivos anuales:</label>
        <input type="number" bind:value={configuracion.diasFestivos} min="10" max="25">
      </div>
      
      <div class="config-item">
        <label>Días de anticipo mínimo:</label>
        <input type="number" bind:value={configuracion.diasAnticipoMinimo} min="1" max="30">
      </div>
    </section>

    <section class="config-card">
      <h2>🔔 Notificaciones</h2>
      
      <div class="config-item">
        <label>
          <input type="checkbox" bind:checked={configuracion.emailNotificaciones}>
          Enviar notificaciones por email
        </label>
      </div>
      
      <div class="config-item">
        <label>
          <input type="checkbox" bind:checked={configuracion.requiereAprobacion}>
          Todas las solicitudes requieren aprobación
        </label>
      </div>
    </section>

    <section class="config-card">
      <h2>👤 Información del Administrador</h2>
      
      <div class="config-item">
        <label>Nombre del administrador:</label>
        <input type="text" value="José Manuel de la Cruz" readonly>
      </div>
      
      <div class="config-item">
        <label>Email del administrador:</label>
        <input type="email" value="josemadelacruhe@gmail.com" readonly>
      </div>
    </section>
  </div>

  <div class="guardar-seccion">
    <button class="btn-guardar" on:click={guardarConfiguracion}>
      💾 Guardar Configuración
    </button>
  </div>
</main>

<style>
  main {
    padding: 20px;
    max-width: 800px;
    margin: 0 auto;
  }

  .actions {
    margin-bottom: 30px;
  }

  .btn-secondary {
    background: #757575;
    color: white;
    padding: 10px 20px;
    text-decoration: none;
    border-radius: 5px;
  }

  .config-sections {
    display: grid;
    gap: 25px;
    margin-bottom: 30px;
  }

  .config-card {
    padding: 25px;
    border: 1px solid #ddd;
    border-radius: 10px;
    background: white;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
  }

  .config-card h2 {
    margin-bottom: 20px;
    color: #333;
    border-bottom: 2px solid #4CAF50;
    padding-bottom: 10px;
  }

  .config-item {
    margin-bottom: 20px;
  }

  .config-item label {
    display: block;
    margin-bottom: 8px;
    font-weight: bold;
    color: #555;
  }

  .config-item input[type="number"],
  .config-item input[type="text"],
  .config-item input[type="email"] {
    width: 100%;
    padding: 12px;
    border: 1px solid #ddd;
    border-radius: 5px;
    font-size: 16px;
  }

  .config-item input[type="checkbox"] {
    margin-right: 10px;
    transform: scale(1.2);
  }

  .config-item input[readonly] {
    background: #f5f5f5;
    cursor: not-allowed;
  }

  .guardar-seccion {
    text-align: center;
  }

  .btn-guardar {
    background: #4CAF50;
    color: white;
    padding: 15px 30px;
    border: none;
    border-radius: 8px;
    font-size: 18px;
    cursor: pointer;
    font-weight: bold;
  }

  .btn-guardar:hover {
    background: #45a049;
    transform: translateY(-2px);
  }
</style>