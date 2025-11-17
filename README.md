# PriorTask - Proyecto DAM (MVP)

Resumen de la actualización
- Proyecto actualizado para compilar con Java 21 (configuración `<release>21</release>` en el `maven-compiler-plugin`).
- Durante la verificación se usó un JDK más reciente (OpenJDK Temurin 25) y la compilación generó `target/priortask-0.1.0.jar` correctamente.

Requisitos
- Java JDK 21 (o superior). Si tienes un JDK más reciente (p. ej. 25) también funcionará.
- Maven 3.6+ (se probó con Maven 3.9.x)

Ejecución en desarrollo
1. Abrir una nueva terminal `cmd.exe` y situarse en la raíz del proyecto:
```cmd
cd /d d:\PriorTask_Project
```
2. Ejecutar con el plugin JavaFX (recomendado):
```cmd
mvn javafx:run
```
3. La primera ejecución crea la base de datos `priorTask.db` en el directorio del proyecto.
4. Registrar una cuenta y probar las operaciones CRUD desde la interfaz.

Generar el JAR del proyecto
- Para compilar y empaquetar (sin tests):
```cmd
mvn -U -DskipTests clean package
```
- El artefacto resultante se genera en `target/priortask-0.1.0.jar`.

Notas sobre ejecución del JAR
- El JAR que genera Maven no incluye las dependencias externas ni la configuración de módulos JavaFX por defecto (no es un "fat-jar"). Por eso `java -jar target\\priortask-0.1.0.jar` puede no arrancar directamente si falta JavaFX en el classpath/module-path.
- Recomendadas:
  - Ejecutar con `mvn javafx:run` (el plugin gestiona `module-path`).
  - Si necesitas un JAR ejecutable con dependencias, puedo añadir y configurar `maven-shade-plugin` para generar un "uber-jar" y añadir `Main-Class` en el `MANIFEST.MF`.

Comprobaciones y diagnóstico
- Para obtener logs detallados durante la compilación:
```cmd
mvn -X -U -DskipTests clean package
```

Si quieres que genere un JAR ejecutable (fat jar) y actualice el `pom.xml` para eso, dímelo y lo implemento.
