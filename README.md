# Taller 7 – Punto 2: API REST de Monedas (Spring Boot + SQL Server)

API REST en Spring Boot sobre la base de datos **Monedas** del profesor (tablas `Moneda`, `Pais`, `CambioMoneda`). Ofrece:

- **CRUD** (listar, obtener, agregar, modificar, eliminar) de las tres tablas.
- El **método web del enunciado**: dado un rango de fechas y una moneda (por ID o por sigla), lista los cambios de esa moneda en ese periodo.
- **Swagger** para documentar y probar la API desde el navegador, igual que en el ejemplo `apiTraduccion` del profesor.

---

## 1. Estructura

```
api-monedas/
├── pom.xml                                 Dependencias: Web MVC, Data JPA, driver SQL Server, Swagger
├── mvnw / mvnw.cmd                         Maven Wrapper (opcional si ya tiene Maven instalado)
├── postman/API_Monedas.postman_collection.json
├── sql/                                    SOLO RESPALDO (no ejecutar si ya tiene la base del profesor)
└── src/main/
    ├── resources/application.properties    Conexión a SQL Server
    └── java/monedas/api/
        ├── ApiApplication.java             Clase principal
        ├── config/SwaggerConfig.java       Configuración de Swagger
        ├── dominio/                        Entidades: Moneda, Pais, CambioMoneda
        │   └── dtos/PeriodoDto.java        Datos de entrada de "listarporperiodo"
        ├── repositorios/                   Interfaces JpaRepository + consultas @Query
        ├── servicios/                      Lógica de negocio
        ├── controladores/                  Métodos web (@RestController) + ManejadorErrores
        └── excepciones/                    ValidacionException (respuesta 400)
```

Arquitectura (la misma de la clase): **Cliente (Postman / navegador) → Controlador (Web API) → Servicio → Repositorio → Base de datos**.

---

## 2. Requisitos

- **JDK 17 o superior** (verificar con `java -version` y `javac -version`).
- **SQL Server** con la base **Monedas** del profesor ya cargada.
- **Maven**: el Maven Wrapper incluido (`mvnw`) o el `apache-maven-3.9.11` que compartió el profesor.
- VS Code y Postman.

---

## 3. Configurar la conexión

En `src/main/resources/application.properties` poner el usuario y la clave de SQL Server:

```properties
spring.datasource.url=jdbc:sqlserver://localhost:1433;databaseName=Monedas;encrypt=false
spring.datasource.username=sa
spring.datasource.password=sa
```

Para que Java pueda conectarse, SQL Server debe tener:
- **Autenticación SQL activa** (SSMS → clic derecho al servidor → Propiedades → Seguridad → *SQL Server and Windows Authentication mode*) y el usuario `sa` habilitado con clave.
- **TCP/IP habilitado en el puerto 1433** (SQL Server Configuration Manager → Protocols → TCP/IP → IPAll → TCP Port 1433) y el servicio reiniciado.

---

## 4. Compilar y ejecutar

Desde la carpeta `api-monedas`, en una terminal (CMD o la terminal de VS Code):

**Con el Maven del profesor** (requiere la variable `MAVEN_HOME` y `%MAVEN_HOME%\bin` en el Path):
```
mvn clean install
mvn spring-boot:run
```

**Con el Maven Wrapper incluido** (no requiere instalar Maven):
```
mvnw clean install
mvnw spring-boot:run
```

La API está lista cuando la consola muestra `Tomcat started on port 8080`.

- Swagger: <http://localhost:8080/swagger-ui/index.html>
- Prueba rápida: <http://localhost:8080/api/monedas>

---

## 5. Métodos web

URL base: `http://localhost:8080`

### Monedas – `/api/monedas`
| Método | Ruta | Respuesta |
|---|---|---|
| GET | `/api/monedas` | 200 con la lista |
| GET | `/api/monedas/{id}` | 200, o 404 si no existe |
| GET | `/api/monedas/sigla/{sigla}` | 200, o 404 |
| POST | `/api/monedas` | 201 con la moneda creada |
| PUT | `/api/monedas` | 200, o 404 si no existe |
| DELETE | `/api/monedas/{id}` | 204, o 409 si no existe o está en uso |
| GET / POST | `/api/monedas/listarporperiodo` | **Método del enunciado** |

### Países – `/api/paises`
| Método | Ruta |
|---|---|
| GET | `/api/paises` |
| GET | `/api/paises/{id}` |
| GET | `/api/paises/moneda/{idMoneda}` |
| POST | `/api/paises` |
| PUT | `/api/paises` |
| DELETE | `/api/paises/{id}` |

### Cambios de moneda – `/api/cambiosmoneda`
| Método | Ruta |
|---|---|
| GET | `/api/cambiosmoneda/{id}` |
| GET | `/api/cambiosmoneda/moneda/{idMoneda}` |
| GET | `/api/cambiosmoneda/periodo/{idMoneda}/{desde}/{hasta}` |
| POST | `/api/cambiosmoneda` |
| PUT | `/api/cambiosmoneda` |
| DELETE | `/api/cambiosmoneda/{id}` |

### Ejemplos

**Agregar moneda** – `POST /api/monedas`
```json
{ "id": 0, "nombre": "Barra Costeña", "sigla": "BAR", "emisor": "Banco Costeño", "simbolo": "B$" }
```

**Agregar país** – `POST /api/paises`
```json
{ "id": 0, "nombre": "República Costeña", "codigoAlfa2": "RC", "codigoAlfa3": "RCO", "moneda": { "id": 178 } }
```

**Agregar cambio** – `POST /api/cambiosmoneda`
```json
{ "id": 0, "moneda": { "id": 178 }, "fecha": "2030-01-01", "valor": 4100.5 }
```

**Listar cambios por periodo** – `GET /api/monedas/listarporperiodo` (Postman: Body → raw → JSON)
```json
{ "desde": "2018-01-01", "hasta": "2018-06-01", "sigla": "COP" }
```
También acepta `"idMoneda": 1` en lugar de `"sigla"`. En Swagger usar **POST**, porque Swagger no envía body en peticiones GET.

Respuesta:
```json
[
  {
    "id": 12345,
    "moneda": { "id": 1, "nombre": "...", "sigla": "COP", "simbolo": "$", "emisor": "..." },
    "fecha": "2018-01-01",
    "valor": 2984.0
  }
]
```

### Errores
| Código | Cuándo |
|---|---|
| 400 | Faltan datos obligatorios, JSON mal formado, fechas invertidas, moneda inexistente al agregar un país o un cambio |
| 404 | El registro consultado o modificado no existe, o la sigla o id de moneda del periodo no existe |
| 409 | Se intenta eliminar algo inexistente o en uso, o se repite una moneda (nombre) o un cambio (misma moneda y fecha) |

---

## 6. Probar con Postman

1. Postman → **Import** → `postman/API_Monedas.postman_collection.json`.
2. Ejecutar las carpetas **en orden (1 a 5)**. Al agregar una moneda, un país o un cambio, Postman guarda automáticamente el Id generado. Modificar y Eliminar usan ese Id.
3. En la carpeta 5, la prueba *"eliminar moneda en uso"* usa el id 1. Si ese id no está en uso, cámbielo por el id del COP (lo muestra *"Obtener moneda por sigla"*).

### Guion para la demostración
1. Mostrar las tablas en SSMS.
2. `mvn spring-boot:run` → consola con *Tomcat started on port 8080*.
3. Abrir Swagger (`/swagger-ui/index.html`) y mostrar los tres controladores.
4. En Postman: CRUD de moneda → país con esa moneda → cambio con esa moneda.
5. **Método del enunciado:** cambios del COP entre 2018-01-01 y 2018-06-01.
6. Errores: moneda inexistente (404), cambio repetido (409), fechas invertidas (400).
7. Explicar las capas: `@Entity` → `JpaRepository` / `@Query` → `@Service` → `@RestController`.

---

## 7. Decisiones de diseño
- **Nombres exactos de columnas:** `PhysicalNamingStrategyStandardImpl` evita que Spring convierta `IdMoneda` en `id_moneda`.
- **CambioMoneda** usa su columna `Id` autonumérica como clave. La regla "un cambio por moneda y fecha" la garantiza el índice único `ixCambioMoneda` de la base.
- **Columnas binarias** (`Imagen`, `Mapa`, `Bandera`): no se mapean, así las respuestas quedan livianas. Al modificar un registro, esas columnas no se tocan.
- **`ddl-auto=none`:** la API no altera la estructura de la base.

---

## 8. Problemas comunes
| Síntoma | Solución |
|---|---|
| `'mvn' no se reconoce como comando` | Usar `mvnw`, o configurar `MAVEN_HOME` y el Path |
| `port 1433 has failed` | Habilitar TCP/IP en el puerto 1433 y reiniciar el servicio SQL Server |
| `Login failed for user 'sa'` | Revisar usuario y clave en `application.properties` y activar la autenticación SQL |
| `Invalid column name '...'` | Una columna de la base tiene otro nombre: corregirlo en la anotación `@Column` de la entidad |
| `Port 8080 was already in use` | Cerrar la otra aplicación o agregar `server.port=8081` |
