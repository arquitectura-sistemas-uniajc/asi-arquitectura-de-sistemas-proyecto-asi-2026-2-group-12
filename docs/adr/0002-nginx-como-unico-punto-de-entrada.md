# ADR-0002: Nginx como único punto de entrada

- **Estado:** Aceptada
- **Fecha:** 2026-11-28

## Contexto
El frontend debe servirse separado de la API, y la API no debe ser alcanzable desde afuera. Hace falta un único punto que reciba el tráfico.

## Decisión
Nginx 1.27 es el único contenedor con `ports`. Sirve los archivos estáticos de `src/web` y reenvía `/api/` a `http://api:3000`. Tiene un `location = /nginx-health` propio. Tiempos: conexión 5 s, lectura 15 s.

## Alternativas descartadas
- **Publicar la API directamente:** amplía la superficie de ataque y obliga a configurar CORS.
- **Servir el frontend desde la API:** mezcla dos piezas que el enunciado pide separar.
- **Application Load Balancer:** ver ADR-0001 (costo).

## Consecuencias
- (+) Un solo puerto expuesto; el navegador nunca conoce la API ni la base.
- (+) Sin CORS: la página y la API comparten origen.
- (-) Nginx es un punto único de falla.
- (-) Hoy solo escucha en HTTP (80). **Falta cifrado en tránsito**, requisito del Hito 2.
- (-) Con más de una réplica de la API, Nginx debe recargarse para ver las nuevas direcciones (ver ADR-0006).

## RNF que la justifica
RNF-4 (un solo puerto expuesto) y RNF-1 (verificación de salud entre API).

## Evento que obligaría a revertirla
Si hace falta verificación de salud activa o más de una instancia del proxy: se cambia a HAProxy o a un balanceador de AWS.
