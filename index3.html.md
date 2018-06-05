<!doctype html>
<html>
  <head>
    <meta charset="utf-8">
  <title>Datos Personales</title>
  </head>
<body>
    <form action="correo@jajamail.com" method="post" enctype="text/plain">
      <fieldset>
        <br>
          <legend>Datos Personales</legend>
            <label for="Nombre">Nombre:</label>
              <input placeholder="escriba su nombre" type="text" size="20" maxlength="20" required>
        <br><br>
            <label for="Apellido">Apellido: </label>
              <input placeholder="escriba su apellido" type="text" name="apellidos" size="20" maxlength="20" required>
        <br><br>
            <label for="Cedula">Cedula: </label>
              <input placeholder="sin puntos ni guiones" type="number" name="Cedula" size="20" minlength="8" maxlength="8" required>
        <br><br>
            <label for="Edad">Edad: </label>
              <input placeholder="00" type="number" name="Edad" size="10" min="18" max="70" maxlength="2">
        <br><br>
            <label for="Telefono">Telefono: </label>
              <input placeholder="ingrese su telefono" type="number" name="Telefono" size="50" maxlength="8" required>
        <br><br>
            <laber for="Correo">Correo electrónico: </label>
              <input placeholder="ejemplo@correo.com" type="E-mail" name="correo" size="20" maxlength="50" required>
        <br><br>
            <label for="Direccion">Dirreción: </label>
              <input placeholder="direccion num./ ap." type="textarea" name="Direccion" size="20" maxlength="50" required>
          <br><br>
            <label for="Lug.Nac">Lugar de Nacimiento: </label>
              <select id="Depto." name="Departamento">
                  <option>Artigas</option>
                  <option>Canelones</option>
                  <option>Cerro Largo</option>
                  <option>Colonia</option>
                  <option>Durazno</option>
                  <option>Flores</option>
                  <option>Florida</option>
                  <option>Lavalleja</option>
                  <option>Maldonado</option>
                  <option selected>Montevideo</option>
                  <option>Paysandu</option>
                  <option>Río Negro</option>
                  <option>Rivera</option>
                  <option>Rocha</option>
                  <option>Salto</option>
                  <option>San José</option>
                  <option>Soriano</option>
                  <option>Tacuarembó</option>
                  <option>Treinta y Tres</option>
              </select>
          <br><br>
            <label for="Sexo">Sexo:</Label>
          <br><br>
            <input type="radio" name="Genero" value="Masculino">Masculino<br>
            <input type="radio" name="Genero" value="Femenino">Femenino<br>
            <input type="radio" name="Genero" value="Otro">Otro<br>
          <br><br>
            <label for="Edu">Educacion:</label>
          <br><br>
            <input type="checkbox" name="Primaria" value="Primaria">Primaria<br>
            <input type="checkbox" name="Ciclo Basico" value="CicloBasico">Ciclo Basico<br>
            <input type="checkbox" name="Bachillerato" value="Bachillerato" checked>Bachillerato<br>
            <input type="checkbox" name="UTU" value="UTU">UTU<br>
            <input type="checkbox" name="Universidad" value="Universidad">Universidad<br>
            <input type="checkbox" name="Otros Cursos" value="OtrosCursos">Otros Cursos<br>
          <br><br>
            <label for="Fecha.Nac">Fecha de Nacimiento: </label>
              <input type="date" name="fecha" size="10" required>
        <br><br>
            <label for="Comentarios">Comentarios: </label>
              <br> <textarea cols="50" rows="10"></textarea>
        <br><br>
            <label for="Hermanos">Cantidad de Hermanos: </label>
              <input type="number" name="Edad" size="5" maxlength="5">
    <td>
      <div align="center">
      <input type="submit" value="Enviar formulario">
      <input type="Reset" value="Borrar formulario">
      </div>
    </td>
  </fieldset>
</form>
        <p><a href="index.html">Clickea aca para volver.</a></p>
</body>
</html>
