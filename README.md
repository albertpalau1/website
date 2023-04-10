# website<!DOCTYPE html>
<html>
  <head>
    <title>Mi Portafolio de Product Management</title>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="style.css">
  </head>
  <body>
    <header>
      <h1>Mi Portafolio de Product Management</h1>
    </header>
    <div class="tab">
      <button class="tablinks" onclick="openTab(event, 'sobre-mi')">Sobre mí</button>
      <button class="tablinks" onclick="openTab(event, 'mis-proyectos')">Mis proyectos</button>
      <button class="tablinks" onclick="openTab(event, 'otros')">Otros</button>
      <button class="tablinks" onclick="openTab(event, 'contacto')">Contacto</button>
    </div>
    <div id="sobre-mi" class="tabcontent">
      <h2>Sobre mí</h2>
      <p>Descripción personal</p>
    </div>
    <div id="mis-proyectos" class="tabcontent">
      <h2>Mis proyectos</h2>
      <p>Descripción de proyectos</p>
    </div>
    <div id="otros" class="tabcontent">
      <h2>Otros</h2>
      <p>Descripción de otras secciones</p>
    </div>
    <div id="contacto" class="tabcontent">
      <h2>Contacto</h2>
      <p>Formulario de contacto</p>
    </div>
    <script src="script.js"></script>
  </body>
</html>
