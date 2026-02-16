# ADR 1: MongoDB como Base de Datos

Estado: `Aceptado` 

Fecha: `09/02/2026`

## Contexto:
El proyecto requiere un sistema de almacenamiento para gestionar la información de los usuarios (credenciales, perfiles) y los datos generados por el motor del juego (puntuaciones, estadísticas).

Dado que el desarrollo es iterativo y el equipo está compuesto por 5 miembros con un cronograma académico estricto, necesitamos una solución que permita cambios rápidos en la estructura de los datos sin necesidad de migraciones complejas, que se integre de forma fluida con el stack basado en Node.js y React, y que minimice el tiempo de configuración.

## Decisión:
Utilizaremos MongoDB como base de datos principal, empleando una instancia de MongoDB Atlas para el entorno de producción y contenedores Docker para el desarrollo local.

## Justificación:

1. Flexibilidad de Esquema: Al ser una base de datos orientada a documentos, podemos modificar la estructura de los objetos (como añadir estadísticas de juego) sin afectar a los datos existentes ni detener el desarrollo.

2. Soporte Nativo JSON: El intercambio de datos entre frontend y backend se realiza en JSON. MongoDB usa BSON, lo que elimina la necesidad de capas de transformación complejas.

3. Agilidad: La integración con Node.js es directa, lo que nos facilita el desarrollo.

4. Gratuidad: El uso de MongoDB Atlas nos permite tener una base de datos en la nube sin costes.

## Consecuencias:

Positivas: Mayor velocidad de desarrollo, código más simple al trabajar con objetos JSON y facilidad de despliegue con Docker.

Negativas: La integridad de los datos debe gestionarse más cuidadosamente en la lógica de la aplicación. Si el proyecto requiriera relaciones extremadamente complejas, su gestión en NoSQL podría ser más laboriosa que en una base de datos relacional.