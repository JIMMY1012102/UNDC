# Programación académica: Fundamentos de Data Warehouse

Diagrama jerárquico en forma de árbol: comienza en la parte superior, se divide en cuatro unidades y cada unidad se ramifica en sus cuatro semanas. Cada semana muestra su tema principal y sus subtemas dentro del mismo bloque.

> **Nota:** La semana 15 corresponde a la VIII Jornada de Exposición de Productos Académicos y VII Feria de Investigación Formativa. La semana 16 reúne el consolidado de la evaluación permanente 4 y el examen final. El examen sustitutorio de la semana 17 no se incluye porque este diagrama comprende 16 semanas.

```mermaid
flowchart TB
    A(["PROGRAMACIÓN ACADÉMICA<br/>FUNDAMENTOS DE DATA WAREHOUSE"])

    A --> U1["UNIDAD I<br/>Fundamentos de Data Warehouse"]
    A --> U2["UNIDAD II<br/>Modelado de datos"]
    A --> U3["UNIDAD III<br/>Procesos ETL"]
    A --> U4["UNIDAD IV<br/>Herramientas y consultas"]

    U1 --> S1["SEMANA 1<br/><b>Lineamientos generales del curso</b><br/>• Presentación del sílabo<br/>• Explicación del curso<br/>• Lineamientos y metodología"]
    U1 --> S2["SEMANA 2<br/><b>Conceptos fundamentales de Data Warehouse</b><br/>• Definición de Data Warehouse<br/>• Diferencias entre OLTP y DWH<br/>• Importancia para el análisis de datos<br/>• Arquitectura básica de un DWH"]
    U1 --> S3["SEMANA 3<br/><b>Modelos y arquitecturas de Data Warehouse</b><br/>• Modelo estrella<br/>• Modelo copo de nieve<br/>• Arquitecturas OLAP<br/>• Diseño dimensional desde datos transaccionales"]
    U1 --> S4["SEMANA 4<br/><b>Data Lake y Data Warehouse</b><br/>• Conceptos y características<br/>• Diferencias entre ambos enfoques<br/>• Casos de uso y criterios de elección<br/>• Comparación de implementaciones<br/>• Evaluación permanente 1"]

    U2 --> S5["SEMANA 5<br/><b>Normalización y desnormalización</b><br/>• Conceptos de normalización<br/>• Desnormalización en almacenes de datos<br/>• Conversión de modelos normalizados"]
    U2 --> S6["SEMANA 6<br/><b>Almacenamiento y particionamiento</b><br/>• Estrategias de almacenamiento<br/>• Técnicas de particionamiento<br/>• Impacto en el rendimiento<br/>• Consultas para evaluar rendimiento"]
    U2 --> S7["SEMANA 7<br/><b>Modelado dimensional</b><br/>• Tablas de hechos y dimensiones<br/>• Definición de granularidad<br/>• Jerarquías dimensionales<br/>• Casos de ventas e inventario"]
    U2 --> S8["SEMANA 8<br/><b>Introducción a OLAP y cubos</b><br/>• Fundamentos de OLAP<br/>• Diseño de cubos multidimensionales<br/>• Optimización de cubos<br/>• Implementación con herramientas tecnológicas<br/>• Evaluación permanente 2<br/>• Examen parcial"]

    U3 --> S9["SEMANA 9<br/><b>Fundamentos de procesos ETL</b><br/>• Extracción, transformación y carga<br/>• Flujo de un proceso ETL<br/>• Herramientas y mejores prácticas<br/>• Diagramación de un proceso ETL"]
    U3 --> S10["SEMANA 10<br/><b>Herramientas ETL y enfoque ELT</b><br/>• Comparación ETL y ELT<br/>• Extracción, carga y transformación<br/>• Herramientas de integración de datos<br/>• Configuración y ejecución de un flujo"]
    U3 --> S11["SEMANA 11<br/><b>Seguridad en Data Warehouse</b><br/>• Seguridad y protección de datos<br/>• Gestión de accesos y permisos<br/>• Enmascaramiento de datos<br/>• Políticas de seguridad en entornos de negocio"]
    U3 --> S12["SEMANA 12<br/><b>Auditoría y cumplimiento</b><br/>• Auditorías en entornos Data Warehouse<br/>• Cumplimiento y controles<br/>• Revisión de casos de estudio<br/>• Evaluación permanente 3"]

    U4 --> S13["SEMANA 13<br/><b>Big Data y Data Warehouse</b><br/>• Integración de Big Data con DWH<br/>• Ecosistema Hadoop<br/>• Procesamiento con Apache Spark<br/>• Procesamiento de grandes volúmenes<br/>• Carga de datos en un DWH"]
    U4 --> S14["SEMANA 14<br/><b>Herramientas de visualización y Business Intelligence</b><br/>• Fundamentos de visualización y BI<br/>• Power BI<br/>• Tableau<br/>• Reportes interactivos conectados a un DWH"]
    U4 --> S15["SEMANA 15<br/><b>Exposición de productos académicos</b><br/>• VIII Jornada de Exposición de Productos Académicos<br/>• VII Feria de Investigación Formativa<br/>• Presentación de proyectos y resultados"]
    U4 --> S16["SEMANA 16<br/><b>Cierre y evaluación final</b><br/>• Evaluación permanente 4<br/>• Examen final"]

    classDef raiz fill:#172554,color:#ffffff,stroke:#1e40af,stroke-width:3px
    classDef unidad fill:#dbeafe,color:#172554,stroke:#2563eb,stroke-width:2px
    classDef semana fill:#f8fafc,color:#1e293b,stroke:#94a3b8,stroke-width:1px
    class A raiz
    class U1,U2,U3,U4 unidad
    class S1,S2,S3,S4,S5,S6,S7,S8,S9,S10,S11,S12,S13,S14,S15,S16 semana
```

## Estructura del árbol

- **Raíz:** Programación académica de Fundamentos de Data Warehouse.
- **Primer nivel:** cuatro unidades temáticas.
- **Segundo nivel:** cuatro semanas por unidad; cada bloque incluye el tema y sus subtemas.

| Unidad | Semanas | Eje temático |
|---|---:|---|
| I | 1–4 | Fundamentos de Data Warehouse |
| II | 5–8 | Modelado de datos |
| III | 9–12 | Procesos ETL |
| IV | 13–16 | Herramientas y consultas |
