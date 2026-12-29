# Java JDBC · Pizzería

Gestión de una pizzería en Java con **JDBC + MySQL**, patrón DAO y una
interfaz **JavaFX** esbozada con FXML. Es la versión de la pizzería que
incorpora persistencia en base de datos.

> Práctica de DAM. El código es de aprendizaje y puede tener errores o partes
> sin pulir; se conserva como recuerdo.

## Qué hace

- Modela clientes, productos (pizzas, pastas y bebidas), ingredientes,
  alérgenos, pedidos, líneas de pedido y estados de pedido.
- Tiene controladores y DAO JDBC para clientes, productos y pedidos
  (`JdbcClienteDao`, `JdbcProductoDao`, `JdbcPedidoDao`).
- Incluye una demo de consola en `ies.Main` que crea y prueba datos.
- Aporta una vista JavaFX inicial (`ies.vista.App`, `primary.fxml` y
  `secondary.fxml`).
- Mantiene ficheros de datos de apoyo (`clientes.xml`, `pizzas.xml`,
  `ingredientes.csv`, administradores, etc.).

## Tecnologías

- Java 21
- Maven
- MySQL (`mysql-connector-j`), también SQLite como dependencia
- OpenCSV, JAXB
- JavaFX 13
- JUnit y Mockito

## Estructura

```text
src/main/java/ies/
├── Main.java / Pruebas.java
├── controlador/       controladores, wrappers XML y DAO
│   └── dao/impl/      implementaciones JDBC
├── modelo/            Cliente, Producto, Pizza, Pasta, Bebida, Pedido, ...
├── utils/DatabaseConf.java
└── vista/             App y controladores JavaFX
src/main/resources/ies/thiar/primary.fxml, secondary.fxml
src/test/java/ies/     tests de controladores
```

## Cómo ejecutarlo

1. Prepara una base de datos MySQL llamada `pizzeria`.
2. Ajusta la conexión en `src/main/java/ies/utils/DatabaseConf.java` si tu
   usuario, contraseña o host son distintos.
3. Ejecuta la demo (`ies.Main`) o la vista JavaFX (`ies.vista.App`) desde el
   IDE. Para compilar y pasar los tests:

```bash
mvn test
```

## Notas

- `Main` ejecuta `dropAndCreateTables()`: **borra y recrea las tablas** de la
  base `pizzeria`.
- La conexión y las credenciales de ejemplo están escritas en `DatabaseConf`;
  cámbialas para tu entorno local.
- La interfaz JavaFX está sin terminar; la lógica de consola y los tests son
  la parte más desarrollada.

## La saga de la pizzería

- [java-pizzeria](https://github.com/TxClaptrap/java-pizzeria): primera versión con ficheros.
- **java-jdbc-pizzeria** (este repositorio): JDBC + MySQL.
- [java-jpa-pizzeria](https://github.com/TxClaptrap/java-jpa-pizzeria): JPA/Hibernate.
- [javafx-pizzeria](https://github.com/TxClaptrap/javafx-pizzeria): interfaz JavaFX y facturas PDF.
- [kotlin-compose-pizzeria](https://github.com/TxClaptrap/kotlin-compose-pizzeria): app Android con Compose.
- [java-spring-pizzeria](https://github.com/TxClaptrap/java-spring-pizzeria): Spring Boot + REST + Thymeleaf.

## Estado

Práctica de JDBC/DAO en evolución: base de datos y tests avanzados, interfaz
JavaFX inicial.
