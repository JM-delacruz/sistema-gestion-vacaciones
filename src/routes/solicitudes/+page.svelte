<script>
    // Solicitudes de ejemplo para probar
    let solicitudes = [
      { 
        id: 1, 
        empleado: "Ana García", 
        fechaInicio: "2025-12-23", 
        fechaFin: "2025-12-30", 
        dias: 8, 
        motivo: "Vacaciones de Navidad",
        fechaSolicitud: "2025-11-15"
      },
      { 
        id: 2, 
        empleado: "Carlos López", 
        fechaInicio: "2025-11-20", 
        fechaFin: "2025-11-22", 
        dias: 3, 
        motivo: "Asuntos personales",
        fechaSolicitud: "2025-11-10"
      },
      { 
        id: 3, 
        empleado: "María Rodríguez", 
        fechaInicio: "2025-12-15", 
        fechaFin: "2025-12-20", 
        dias: 6, 
        motivo: "Vacaciones familiares",
        fechaSolicitud: "2025-11-12"
      }
    ];
  
    function aprobarSolicitud(id) {
      alert(`✅ Solicitud ${id} APROBADA por José Manuel de la Cruz`);
      // Aquí más adelante conectaremos con la base de datos
    }
  
    function rechazarSolicitud(id) {
      let motivo = prompt("Motivo del rechazo:");
      if (motivo) {
        alert(`❌ Solicitud ${id} RECHAZADA. Motivo: ${motivo}`);
      }
    }
  </script>
  
  <main>
    <h1>📋 Solicitudes Pendientes de Aprobación</h1>
    
    <div class="actions">
      <span class="contador">🔔 {solicitudes.length} solicitudes pendientes</span>
      <a href="/" class="btn-secondary">🏠 Volver al Dashboard</a>
    </div>
  
    <div class="solicitudes-container">
      {#each solicitudes as solicitud}
        <div class="solicitud-card">
          <div class="solicitud-header">
            <h3>{solicitud.empleado}</h3>
            <span class="fecha-solicitud">Solicitado: {solicitud.fechaSolicitud}</span>
          </div>
          
          <div class="solicitud-detalles">
            <p><strong>📅 Desde:</strong> {solicitud.fechaInicio}</p>
            <p><strong>📅 Hasta:</strong> {solicitud.fechaFin}</p>
            <p><strong>⏰ Días:</strong> {solicitud.dias} días</p>
            <p><strong>📝 Motivo:</strong> {solicitud.motivo}</p>
          </div>
  
          <div class="acciones">
            <button class="btn-aprobar" on:click={() => aprobarSolicitud(solicitud.id)}>
              ✅ APROBAR
            </button>
            <button class="btn-rechazar" on:click={() => rechazarSolicitud(solicitud.id)}>
              ❌ RECHAZAR
            </button>
          </div>
        </div>
      {/each}
    </div>
  </main>
  
  <style>
    main {
      padding: 20px;
      max-width: 1200px;
      margin: 0 auto;
    }
  
    .actions {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 20px;
    }
  
    .contador {
      background: #ff9800;
      color: white;
      padding: 10px 15px;
      border-radius: 25px;
      font-weight: bold;
    }
  
    .btn-secondary {
      background: #757575;
      color: white;
      padding: 10px 20px;
      text-decoration: none;
      border-radius: 5px;
    }
  
    .solicitudes-container {
      display: grid;
      gap: 20px;
    }
  
    .solicitud-card {
      border: 1px solid #ddd;
      padding: 20px;
      border-radius: 10px;
      background: white;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      border-left: 4px solid #ff9800;
    }
  
    .solicitud-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 15px;
    }
  
    .fecha-solicitud {
      background: #e0e0e0;
      padding: 5px 10px;
      border-radius: 15px;
      font-size: 12px;
    }
  
    .solicitud-detalles {
      margin-bottom: 20px;
      line-height: 1.6;
    }
  
    .acciones {
      display: flex;
      gap: 10px;
    }
  
    .btn-aprobar {
      background: #4CAF50;
      color: white;
      padding: 12px 20px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      font-weight: bold;
      flex: 1;
    }
  
    .btn-aprobar:hover {
      background: #45a049;
    }
  
    .btn-rechazar {
      background: #f44336;
      color: white;
      padding: 12px 20px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      font-weight: bold;
      flex: 1;
    }
  
    .btn-rechazar:hover {
      background: #da190b;
    }
  </style>