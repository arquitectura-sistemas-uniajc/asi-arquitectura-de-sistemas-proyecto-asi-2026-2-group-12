# ADR-0007: VPC propia y grupo de seguridad mínimo

- **Estado:** Aceptada
- **Fecha:** 2026-11-28

## Contexto
La instancia debe estar en una red propia, con la menor superficie posible, sin gastar en componentes que cobran por hora.

## Decisión
- VPC `10.0.0.0/16` en us-east-2, una zona de disponibilidad, una subred pública y una privada. Sin NAT Gateway ni endpoints de VPC.
- La instancia va en la subred pública con IP pública. La subred privada queda vacía por ahora.
- Grupo `sg-aulaviva-web`: entrada HTTP 80 desde `0.0.0.0/0` y SSH 22 solo desde la IP del administrador. **Sin reglas para 3000 ni 5432.**
- Todo etiquetado con `Proyecto = aulaviva` y `Owner`. Se trabaja con usuarios IAM, nunca con la raíz.

## Alternativas descartadas
- **NAT Gateway:** cobra por hora y por dato.
- **SSH abierto a todo internet:** invita a ataques de fuerza bruta.
- **Instancia en la subred privada con bastión:** más seguro, pero añade una segunda instancia y más costo.

## Consecuencias
- (+) La base y la API no tienen regla de entrada: no existen para internet.
- (+) Sin costo fijo de NAT.
- (-) Una zona de disponibilidad: si cae, cae el sistema.
- (-) La instancia tiene IP pública. Solo HTTP y SSH la alcanzan, pero es menos estricto que una subred privada.
- (-) Si el administrador cambia de red, la regla SSH deja de servir y hay que actualizarla.
- (-) El puerto 80 va en claro hasta que se agregue TLS.

## RNF que la justifica
RNF-4 (puertos expuestos) y RNF-8 (sin NAT Gateway).

## Evento que obligaría a revertirla
Si se agrega una instancia de base de datos o el grupo dispone de crédito para un NAT Gateway: la instancia de aplicación pasa a una subred privada.
