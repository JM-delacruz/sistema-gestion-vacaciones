<script>
    // Datos estadísticos para el dashboard
    let estadisticas = {
      totalEmpleados: 60,
      solicitudesPendientes: 3,
      vacacionesEnCurso: 8,
      empleadosActivos: 52
    };
  
    let proximasVacaciones = [
      { empleado: "Luis Martín", fechas: "Nov 25-29", dias: 5 },
      { empleado: "Carmen Silva", fechas: "Dic 1-10", dias: 10 },
      { empleado: "Pedro Jiménez", fechas: "Dic 23-31", dias: 9 }
    ];
  </script>
  
  <main>
    <h1>📊 Dashboard - Resumen Ejecutivo</h1>
    
    <div class="actions">
      <span class="fecha-actual">📅 Hoy: {new Date().toLocaleDateString('es-ES')}</span>
      <a href="/" class="btn-secondary">🏠 Volver al Menú Principal</a>
    </div>
  
    <div class="estadisticas-grid">
      <div class="stat-card empleados">
        <h3>👥 Total Empleados</h3>
        <div class="numero">{estadisticas.totalEmpleados}</div>
      </div>
      
      <div class="stat-card pendientes">
        <h3>⏳ Solicitudes Pendientes</h3>
        <div class="numero">{estadisticas.solicitudesPendientes}</div>
      </div>
      
      <div class="stat-card vacaciones">
        <h3>🏖️ En Vacaciones Ahora</h3>
        <div class="numero">{estadisticas.vacacionesEnCurso}</div>
      </div>
      
      <div class="stat-card activos">
        <h3>💼 Empleados Activos</h3>
        <div class="numero">{estadisticas.empleadosActivos}</div>
      </div>
    </div>
  
    <div class="proximamente">
      <h2>🗓️ Próximas Vacaciones</h2>
      <div class="proximas-lista">
        {#each proximasVacaciones as vacacion}
          <div class="proxima-card">
            <span class="empleado">{vacacion.empleado}</span>
            <span class="fechas">{vacacion.fechas}</span>
            <span class="dias">{vacacion.dias} días</span>
          </div>
        {/each}
      </div>
    </div>
  
    <div class="acciones-rapidas">
      <h2>⚡ Acciones Rápidas</h2>
      <div class="botones-rapidos">
        <a href="/solicitudes" class="btn-accion">📋 Ver Solicitudes</a>
        <a href="/empleados" class="btn-accion">👥 Gestionar Empleados</a>
        <button class="btn-accion">📄 Generar Reporte</button>
      </div>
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
      margin-bottom: 30px;
    }
  
    .fecha-actual {
      background: #2196F3;
      color: white;
      padding: 10px 15px;
      border-radius: 20px;
      font-weight: bold;
    }
  
    .btn-secondary {
      background: #757575;
      color: white;
      padding: 10px 20px;
      text-decoration: none;
      border-radius: 5px;
    }
  
    .estadisticas-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
      margin-bottom: 30px;
    }
  
    .stat-card {
      padding: 25px;
      border-radius: 10px;
      text-align: center;
      color: white;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }
  
    .empleados { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); }
    .pendientes { background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%); }
    .vacaciones { background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%); }
    .activos { background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%); }
  
    .numero {
      font-size: 3em;
      font-weight: bold;
      margin-top: 10px;
    }
  
    .proximamente {
      margin-bottom: 30px;
    }
  
    .proximas-lista {
      display: grid;
      gap: 15px;
    }
  
    .proxima-card {
      display: grid;
      grid-template-columns: 2fr 2fr 1fr;
      padding: 15px;
      background: #f5f5f5;
      border-radius: 8px;
      align-items: center;
    }
  
    .empleado {
      font-weight: bold;
    }
  
    .fechas {
      color: #666;
    }
  
    .dias {
      background: #4CAF50;
      color: white;
      padding: 5px 10px;
      border-radius: 15px;
      text-align: center;
      font-size: 12px;
    }
  
    .botones-rapidos {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 15px;
    }
  
    .btn-accion {
      background: #4CAF50;
      color: white;
      padding: 15px 20px;
      text-decoration: none;
      border-radius: 8px;
      text-align: center;
      border: none;
      cursor: pointer;
      font-size: 16px;
    }
  
    .btn-accion:hover {
      background: #45a049;
    }
  </style>