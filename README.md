<p align="center">
    <a href="https://www.djangoproject.com/" target="_blank">
        <img src="https://static-djangoproject-com.translate.goog/img/logos/django-logo-negative.svg?_x_tr_sl=en&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=tc" width="400" alt="Django Logo">
    </a>
</p>

<h1 align="center" >Proyecto Asistencia Vehicular</h1>
<p>Este proyecto está construido sobre el framework Django y utiliza Python para la gestión de servicios de asistencia vehicular.</p>
<hr>
<table width="100%">
    <tr>
        <td width="70%" valign="top">
            <h2>GUÍA DE INSTALACIÓN</h2>
            <h3>1. Crear y Activar el Entorno Virtual</h3>
            <p>Para asegurar el aislamiento de dependencias:</p>
            <pre><code>python -m venv venv</code></pre>
          <pre><code>source venv/bin/activate</code></pre>
            <h3>2. Preparar el Proyecto</h3>
            <p>Una vez activo el entorno (el prompt mostrará <code>(venv)</code>):</p>
            <h4>2.1 Instalar las dependencias</h4>
            <p>Se instalan todas las librerías listadas en <code>requirements.txt</code>.</p>
            <pre><code>(venv) ❯ pip install -r requirements.txt</code></pre>
            <h4>2.2 Ejecutar las migraciones</h4>
            <p>Se crea la base de datos local y las tablas iniciales de Django.</p>
            <pre><code>(venv) ❯ python manage.py migrate</code></pre>
            <h3>3. Arrancar el Servidor</h3>
            <p>Inicia el servidor de desarrollo local. Acceder en <code>http://127.0.0.1:8000/</code>.</p>
            <pre><code>(venv) ❯ python manage.py runserver</code></pre>
            <h3>4. Salir del Entorno Virtual</h3>
            <p>Para volver al ambiente global del sistema:</p>
            <pre><code>(venv) ❯ deactivate</code></pre>
        </td>
        <td width="30%" valign="top" align="justify">
            <img src="https://www.ayuware.es/blog/wp-content/uploads/2022/01/para-que-sirve-el-sistema-de-informacion-geografica-1200x900.jpg" alt="Imagen
              representativa de Sistemas de Información Geográfica (GIS)" width="100%">
              <p>Un SIG es una herramienta que captura, almacena, analiza y gestiona datos de todo tipo referenciados a la superficie terrestre (datos geográficos). En la vida cotidiana, los SIG son la base de aplicaciones de navegación (Google Maps, Waze), servicios de localización de negocios y análisis de rutas.</p>
		<h4>Aplicación Directa en el Proyecto</h4>
		<p>La finalidad de este portal es actuar como un <b></b>agregador y visualizador de servicios de asistencia vehicular</b>, utilizando las capacidades de un SIG para:</p>
		<ul>
		    <li><strong>Geocodificación:</strong> Convertir las direcciones de las instituciones (talleres, grúas, hospitales) en coordenadas geográficas (latitud y longitud).</li>
		    <li><strong>Análisis de Proximidad:</strong> Calcular la distancia real entre la ubicación actual del conductor y las instituciones registradas.</li>
		    <li><strong>Visualización Espacial:</strong> Mostrar los puntos de servicio disponibles en un mapa interactivo (cerca del usuario), brindando asistencia rápida y eficiente al conductor en apuros.</li>
		</ul>
        </td>
    </tr>
</table>
<hr>
