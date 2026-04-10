# Prueba Técnica

Este proyecto despliega un entorno completo de gestión de pacientes utilizando Docker para orquestar la API, el Frontend y la Base de Datos.

## 🚀 Cómo ejecutar el proyecto

Sigue estos pasos para poner en marcha la aplicación:

1.  **Clonar el repositorio:**
    ```bash
    git clone [https://github.com/AbrahamBass/prueba-tecnica-compose.git](https://github.com/AbrahamBass/prueba-tecnica-compose.git)
    cd prueba-tecnica-compose
    ```

2.  **Desplegar con Docker Compose:**
    Asegúrate de tener Docker abierto y ejecuta:
    ```bash
    docker-compose up --build
    ```

3.  **Confirmar el inicio:**
    La API aplicará las migraciones automáticamente. El sistema estará listo cuando veas en la terminal:  
    `prueba-api  | Application started.`

---

## 🔗 Enlaces de acceso

* **Frontend (Angular 16):** [http://localhost:4200](http://localhost:4200)
* **Backend API (.NET 10):** [http://localhost:8080](http://localhost:8080)
* **Swagger UI:** [http://localhost:8080/swagger](http://localhost:8080/swagger)

---

## 🛠️ Infraestructura y Persistencia

* **Base de Datos:** SQL Server 2022. La base de datos `PruebaDb` y sus tablas se crean automáticamente mediante Entity Framework Migrations al arrancar.
* **Volúmenes:** Se utiliza el volumen `sql_data` para persistir la información de la base de datos entre reinicios.
* **Redes:** Los servicios se comunican internamente mediante una red bridge de Docker; el frontend accede a la API mediante `localhost:8080`.

## 🧹 Limpieza

Para detener los servicios:
```bash
docker-compose down