# Vivero Raices Urbanas

Proyecto del **Examen Transversal** de la asignatura **Desarrollo Orientado a Objetos** (seccion 002V), DuocUC.

Aplicación de escritorio para gestionar los pedidos de plantas de un vivero: registro de compradores y de pedidos de plantas de interior y plantines de huerto.

## Tecnologias

- Java 21
- JavaFX 21 (interfaz gráfica con FXML y CSS)
- Maven
- MySQL (conexión mediante JDBC)

## Estructura del repositorio

Entrega_ViveroRaicesUrbanas.zip
├── ViveroRaicesUrbanas_FINAL/   -> Proyecto Maven (código fuente)
│   └── src/main/java/cl/duoc/vivero/
│       ├── model/        Clases del dominio (Comprador, PedidoPlantas, PlantaInterior, PlantinHuerto, etc.)
│       ├── dao/          Acceso a datos (JDBC)
│       ├── repository/   Repositorios
│       ├── controller/   Controladores de la interfaz
│       ├── config/       Conexión a la base de datos
│       └── exception/    Excepciones de negocio
└── base_de_datos/
    ├── vivero_raices_urbanas.sql        -> Script de creación de la base de datos
    └── MER_vivero_raices_urbanas.png    -> Modelo Entidad-Relación

## como ejecutar

1. Descomprimir `Entrega_ViveroRaicesUrbanas.zip`.
2. Crear la base de datos ejecutando el script `base_de_datos/vivero_raices_urbanas.sql` en MySQL.
3. Revisar usuario y contraseña en `ViveroRaicesUrbanas_FINAL/src/main/resources/database.properties`.
4. Desde la carpeta `ViveroRaicesUrbanas_FINAL`, ejecutar:

```bash
./mvnw javafx:run
```

(En Windows: `mvnw.cmd javafx:run`)

## Autora

Isidora Vargas
