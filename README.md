# TiendaTech

Tienda en línea de tecnología hecha en Java con Spring Boot. Proyecto de curso, desarrollado con la guía de las clases.

## Tecnologías
Java 24, Spring Boot 3.5.6, Spring Data JPA, Thymeleaf, MySQL, Lombok, Bootstrap 5 y Firebase Storage para las imágenes.

## Qué incluye
- Mantenimiento de categorías y productos.
- Consultas de productos.
- Carga de imágenes a Firebase Storage.

## Cómo ejecutarlo
1. Crear la base de datos en MySQL (el script no está incluido).
2. Definir las variables de entorno `DB_PASSWORD`, `FIREBASE_BUCKET` y `FIREBASE_JSON`.
3. Poner la clave de Firebase en la carpeta `firebase` de los recursos. Esa carpeta está en `.gitignore` y no debe subirse.
4. Ejecutar `mvn spring-boot:run`.
