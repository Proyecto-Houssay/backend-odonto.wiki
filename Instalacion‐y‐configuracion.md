# Instalación y configuración

## Requisitos

Antes de ejecutar el proyecto se necesita instalar:

- Java JDK
- Maven
- Git
- IDE, por ejemplo IntelliJ IDEA, Eclipse o Visual Studio Code
- Base de datos utilizada por el proyecto

## Clonar el repositorio

Ejecutar:

```bash
git clone URL_DEL_REPOSITORIO

Luego ingresar a la carpeta:

cd backend-odonto
Instalar dependencias

Ejecutar:

mvn clean install
Configuración

La configuración del proyecto se encuentra en:

src/main/resources/application.properties
Ejecutar el backend

El proyecto puede ejecutarse utilizando:

mvn spring-boot:run

También puede ejecutarse directamente desde el IDE mediante la clase principal de Spring Boot.

Verificar el funcionamiento

Una vez iniciado el servidor, se puede acceder al backend mediante:

http://localhost:8080

