# Entregable 2 de Arquitectura del Software

Práctica de la asignatura Arquitectura del Software (Universidad de Murcia, 2013): un servicio web SOAP que busca películas y reúne su información a partir de la API de productos de Amazon.

## Servicio

`BuscadorPeliculas` (`src/es/um/arso/server/`), hecho con JAX-WS:

- `buscarPorTitulo(titulo)`: las películas que coinciden con un título.
- `obtenerInformacion(identificador)`: la información de una película.

## Estructura

| Carpeta | Contenido |
|---|---|
| `src/es/um/arso/` | el servicio, el buscador y el cliente |
| `src/com/ecs/client/jax/` | clases generadas a partir del WSDL de Amazon |
| `xml/` | esquemas XML de películas y críticas |
| `wsdl/` | WSDL de Amazon |
| `WebContent/` | la aplicación web, con la hoja XSL que genera el HTML de una película |

## Ejecución

Se hizo con JDK 1.6 y Tomcat, con las librerías de JAX-WS en el `lib` de Tomcat. Los pasos para generar las clases y desplegar el WAR están en `notas.txt`. Hacen falta claves propias de la API de Amazon.

Proyecto académico, sin mantenimiento.
