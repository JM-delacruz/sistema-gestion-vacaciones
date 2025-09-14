<script>
    // Lista temporal de empleados para probar
    let empleados = [
      { id: 1, nombre: "Ana García", email: "ana@empresa.com", fechaIngreso: "2023-01-15", vacacionesTomadas: 5, vacacionesDisponibles: 25 },
      { id: 2, nombre: "Carlos López", email: "carlos@empresa.com", fechaIngreso: "2022-06-10", vacacionesTomadas: 12, vacacionesDisponibles: 18 },
      { id: 3, nombre: "María Rodríguez", email: "maria@empresa.com", fechaIngreso: "2023-03-20", vacacionesTomadas: 3, vacacionesDisponibles: 27 }
    ];
  </script>
  
  <main>
    <h1>👥 Gestión de Empleados</h1>
    
    <div class="actions">
      <button class="btn-primary">➕ Añadir Empleado</button>
      <a href="/" class="btn-secondary">🏠 Volver al Dashboard</a>
    </div>
  
    <div class="empleados-grid">
      {#each empleados as empleado}
        <div class="empleado-card">
          <h3>{empleado.nombre}</h3>
          <p><strong>Email:</strong> {empleado.email}</p>
          <p><strong>Fecha ingreso:</strong> {empleado.fechaIngreso}</p>
          <div class="vacaciones-info">
            <span class="vacaciones-tomadas">Tomadas: {empleado.vacacionesTomadas}</span>
            <span class="vacaciones-disponibles">Disponibles: {empleado.vacacionesDisponibles}</span>
          </div>
          <div class="acciones">
            <button class="btn-small">✏️ Editar</button>
            <button class="btn-small">📋 Ver Historial</button>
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
      gap: 10px;
      margin-bottom: 20px;
    }
  
    .btn-primary {
      background: #4CAF50;
      color: white;
      padding: 10px 20px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
  
    .btn-secondary {
      background: #757575;
      color: white;
      padding: 10px 20px;
      text-decoration: none;
      border-radius: 5px;
    }
  
    .empleados-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 20px;
    }
  
    .empleado-card {
      border: 1px solid #ddd;
      padding: 20px;
      border-radius: 10px;
      background: white;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
  
    .vacaciones-info {
      display: flex;
      gap: 10px;
      margin: 10px 0;
    }
  
    .vacaciones-tomadas {
      background: #ffeb3b;
      padding: 5px 10px;
      border-radius: 15px;
      font-size: 12px;
    }
  
    .vacaciones-disponibles {
      background: #4caf50;
      color: white;
      padding: 5px 10px;
      border-radius: 15px;
      font-size: 12px;
    }
  
    .acciones {
      display: flex;
      gap: 10px;
      margin-top: 15px;
    }
  
    .btn-small {
      padding: 8px 12px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      background: #2196F3;
      color: white;
      font-size: 12px;
    }
  </style>