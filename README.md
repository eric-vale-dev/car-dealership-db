# Car Dealership Database

Este proyecto es una práctica de la materia **Bases de Datos para Ingeniería**. Consiste en el diseño conceptual y la implementación en SQL de una base de datos relacional para gestionar las operaciones de una agencia de automóviles.

## 📌 Propósito del Proyecto
El objetivo principal es aplicar los conceptos de modelado de datos, creando un diagrama Entidad-Relación (ER) y traduciéndolo a un esquema físico utilizando MySQL/MariaDB. La base de datos permite registrar el catálogo de vehículos, gestionar los perfiles de compradores y vendedores, y administrar las transacciones de compra y seguros.

## 🛠️ Tecnologías Utilizadas
* **Gestor de Base de Datos:** MariaDB / MySQL
* **Herramientas:** phpMyAdmin, SQL

##  Estructura de la Base de Datos (Modelo ER)
El sistema está diseñado en torno a las siguientes entidades principales:

* **Catálogo de Autos:** `marca`, `modelo`, `puertas`, `segmento`, `costo del auto`.
* **Actores:** `vendedor`, `comprador`.
* **Transacciones:** `compra`, `seguros`.
