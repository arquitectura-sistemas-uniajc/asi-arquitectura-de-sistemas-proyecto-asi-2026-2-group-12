# C4 Nivel 1: Contexto

```mermaid
flowchart TB
    est(["Estudiante<br/>[Persona]<br/>Consulta evaluaciones y se inscribe"])
    doc(["Docente<br/>[Persona]<br/>Publica material y evaluaciones"])
    coord(["Coordinador académico<br/>[Persona]<br/>Consulta matrículas y resultados"])

    sis["AulaViva<br/>[Sistema]<br/>Plataforma de evaluaciones en línea<br/>con cupo por evaluación"]

    academico["Sistema Académico Institucional<br/>[Sistema externo]<br/>Fuente oficial de matrículas"]
    correo["Servicio de Correo<br/>[Sistema externo]<br/>Entrega notificaciones"]

    est -->|"Usa (HTTPS)"| sis
    doc -.->|"Usa"| sis
    coord -.->|"Usa"| sis
    sis -.->|"Valida matrícula<br/>(diseño, asíncrono)"| academico
    sis -.->|"Envía notificaciones<br/>(diseño, asíncrono)"| correo
```

Líneas continuas: lo que la aplicación base hace hoy. Líneas punteadas: roles y
sistemas externos del dominio que la aplicación base todavía no usa
(ver `requerimientos.md`, sección 5).
