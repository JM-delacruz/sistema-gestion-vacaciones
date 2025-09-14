<script>
	// Aquí irá la lógica de JavaScript más adelante
  </script>
  
  <main>
	<header>
	  <h1>🏢 Sistema de Gestión de Vacaciones</h1>
	  <h2>Administrador: José Manuel de la Cruz</h2>
	</header>
  
	<nav>
		<div class="menu-buttons">
		  <a href="/empleados" class="menu-btn">👥 Gestionar Empleados</a>
		  <a href="/solicitudes" class="menu-btn">📋 Solicitudes Pendientes</a>
		  <a href="/dashboard" class="menu-btn">📊 Dashboard</a>
		  <a href="/configuracion" class="menu-btn">⚙️ Configuración</a>
		</div>
	  </nav>
  
	<section class="welcome">
	  <h3>¡Bienvenido al sistema!</h3>
	  <p>Desde aquí puedes gestionar las vacaciones de tus 60 empleados.</p>
	  <p>📈 <strong>Estado actual:</strong> Sistema funcionando correctamente</p>
	</section>
  </main>
  
  <style>
	main {
	  padding: 20px;
	  max-width: 1200px;
	  margin: 0 auto;
	  font-family: Arial, sans-serif;
	}
  
	header {
	  text-align: center;
	  margin-bottom: 30px;
	  padding: 20px;
	  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
	  color: white;
	  border-radius: 10px;
	}
  
	nav {
	  margin-bottom: 30px;
	}
  
	.menu-buttons {
	  display: grid;
	  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
	  gap: 15px;
	  margin: 20px 0;
	}
  
	.menu-btn {
  padding: 15px 20px;
  font-size: 16px;
  background: #4CAF50;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
  text-decoration: none;
  display: block;
  text-align: center;
}

.menu-btn:hover {
  background: #45a049;
  transform: translateY(-2px);
}
  
	.welcome {
	  background: #f5f5f5;
	  padding: 20px;
	  border-radius: 10px;
	  border-left: 4px solid #4CAF50;
	}
  </style>