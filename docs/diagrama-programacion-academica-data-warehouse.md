# Programación académica: Fundamentos de Data Warehouse

Diagrama de árbol jerárquico: desde el tema general se desprenden las cuatro unidades; de cada unidad salen sus semanas y, de cada semana, ramas independientes para cada subtema.

> **Nota:** La semana 15 corresponde a la VIII Jornada de Exposición de Productos Académicos y VII Feria de Investigación Formativa. La semana 16 reúne el consolidado de la evaluación permanente 4 y el examen final. El examen sustitutorio de la semana 17 no se incluye porque este diagrama comprende 16 semanas.

```mermaid
flowchart TB
    A(["PROGRAMACIÓN ACADÉMICA<br/>FUNDAMENTOS DE DATA WAREHOUSE"])

    A --> U1["UNIDAD I<br/>Fundamentos de Data Warehouse"]
    A --> U2["UNIDAD II<br/>Modelado de datos"]
    A --> U3["UNIDAD III<br/>Procesos ETL"]
    A --> U4["UNIDAD IV<br/>Herramientas y consultas"]

    U1 --> S1["SEMANA 1<br/><b>Lineamientos generales del curso</b>"]
    S1 --> T1_1["Presentación del sílabo"]
    S1 --> T1_2["Explicación del curso"]
    S1 --> T1_3["Lineamientos y metodología"]

    U1 --> S2["SEMANA 2<br/><b>Conceptos fundamentales de Data Warehouse</b>"]
    S2 --> T2_1["Definición de Data Warehouse"]
    S2 --> T2_2["Diferencias entre OLTP y DWH"]
    S2 --> T2_3["Importancia para el análisis de datos"]
    S2 --> T2_4["Arquitectura básica de un DWH"]

    U1 --> S3["SEMANA 3<br/><b>Modelos y arquitecturas de Data Warehouse</b>"]
    S3 --> T3_1["Modelo estrella"]
    S3 --> T3_2["Modelo copo de nieve"]
    S3 --> T3_3["Arquitecturas OLAP"]
    S3 --> T3_4["Diseño dimensional desde datos transaccionales"]

    U1 --> S4["SEMANA 4<br/><b>Data Lake y Data Warehouse</b>"]
    S4 --> T4_1["Conceptos y características"]
    S4 --> T4_2["Diferencias entre ambos enfoques"]
    S4 --> T4_3["Casos de uso y criterios de elección"]
    S4 --> T4_4["Comparación de implementaciones"]
    S4 --> T4_5["Evaluación permanente 1"]

    U2 --> S5["SEMANA 5<br/><b>Normalización y desnormalización</b>"]
    S5 --> T5_1["Conceptos de normalización"]
    S5 --> T5_2["Desnormalización en almacenes de datos"]
    S5 --> T5_3["Conversión de modelos normalizados"]

    U2 --> S6["SEMANA 6<br/><b>Almacenamiento y particionamiento</b>"]
    S6 --> T6_1["Estrategias de almacenamiento"]
    S6 --> T6_2["Técnicas de particionamiento"]
    S6 --> T6_3["Impacto en el rendimiento"]
    S6 --> T6_4["Consultas para evaluar rendimiento"]

    U2 --> S7["SEMANA 7<br/><b>Modelado dimensional</b>"]
    S7 --> T7_1["Tablas de hechos y dimensiones"]
    S7 --> T7_2["Definición de granularidad"]
    S7 --> T7_3["Jerarquías dimensionales"]
    S7 --> T7_4["Casos de ventas e inventario"]

    U2 --> S8["SEMANA 8<br/><b>Introducción a OLAP y cubos</b>"]
    S8 --> T8_1["Fundamentos de OLAP"]
    S8 --> T8_2["Diseño de cubos multidimensionales"]
    S8 --> T8_3["Optimización de cubos"]
    S8 --> T8_4["Implementación con herramientas tecnológicas"]
    S8 --> T8_5["Evaluación permanente 2"]
    S8 --> T8_6["Examen parcial"]

    U3 --> S9["SEMANA 9<br/><b>Fundamentos de procesos ETL</b>"]
    S9 --> T9_1["Extracción, transformación y carga"]
    S9 --> T9_2["Flujo de un proceso ETL"]
    S9 --> T9_3["Herramientas y mejores prácticas"]
    S9 --> T9_4["Diagramación de un proceso ETL"]

    U3 --> S10["SEMANA 10<br/><b>Herramientas ETL y enfoque ELT</b>"]
    S10 --> T10_1["Comparación ETL y ELT"]
    S10 --> T10_2["Extracción, carga y transformación"]
    S10 --> T10_3["Herramientas de integración de datos"]
    S10 --> T10_4["Configuración y ejecución de un flujo"]

    U3 --> S11["SEMANA 11<br/><b>Seguridad en Data Warehouse</b>"]
    S11 --> T11_1["Seguridad y protección de datos"]
    S11 --> T11_2["Gestión de accesos y permisos"]
    S11 --> T11_3["Enmascaramiento de datos"]
    S11 --> T11_4["Políticas de seguridad en entornos de negocio"]

    U3 --> S12["SEMANA 12<br/><b>Auditoría y cumplimiento</b>"]
    S12 --> T12_1["Auditorías en entornos Data Warehouse"]
    S12 --> T12_2["Cumplimiento y controles"]
    S12 --> T12_3["Revisión de casos de estudio"]
    S12 --> T12_4["Evaluación permanente 3"]

    U4 --> S13["SEMANA 13<br/><b>Big Data y Data Warehouse</b>"]
    S13 --> T13_1["Integración de Big Data con DWH"]
    S13 --> T13_2["Ecosistema Hadoop"]
    S13 --> T13_3["Procesamiento con Apache Spark"]
    S13 --> T13_4["Procesamiento de grandes volúmenes"]
    S13 --> T13_5["Carga de datos en un DWH"]

    U4 --> S14["SEMANA 14<br/><b>Herramientas de visualización y Business Intelligence</b>"]
    S14 --> T14_1["Fundamentos de visualización y BI"]
    S14 --> T14_2["Power BI"]
    S14 --> T14_3["Tableau"]
    S14 --> T14_4["Reportes interactivos conectados a un DWH"]

    U4 --> S15["SEMANA 15<br/><b>Exposición de productos académicos</b>"]
    S15 --> T15_1["VIII Jornada de Exposición de Productos Académicos"]
    S15 --> T15_2["VII Feria de Investigación Formativa"]
    S15 --> T15_3["Presentación de proyectos y resultados"]

    U4 --> S16["SEMANA 16<br/><b>Cierre y evaluación final</b>"]
    S16 --> T16_1["Evaluación permanente 4"]
    S16 --> T16_2["Examen final"]

    classDef raiz fill:#172554,color:#ffffff,stroke:#1e40af,stroke-width:3px
    classDef unidad fill:#dbeafe,color:#172554,stroke:#2563eb,stroke-width:2px
    classDef semana fill:#eff6ff,color:#172554,stroke:#3b82f6,stroke-width:1.5px
    classDef subtema fill:#ffffff,color:#1e293b,stroke:#94a3b8,stroke-width:1px
    class A raiz
    class U1,U2,U3,U4 unidad
    class S1,S2,S3,S4,S5,S6,S7,S8,S9,S10,S11,S12,S13,S14,S15,S16 semana
    class T1_1,T1_2,T1_3,T2_1,T2_2,T2_3,T2_4,T3_1,T3_2,T3_3,T3_4,T4_1,T4_2,T4_3,T4_4,T4_5,T5_1,T5_2,T5_3,T6_1,T6_2,T6_3,T6_4,T7_1,T7_2,T7_3,T7_4,T8_1,T8_2,T8_3,T8_4,T8_5,T8_6,T9_1,T9_2,T9_3,T9_4,T10_1,T10_2,T10_3,T10_4,T11_1,T11_2,T11_3,T11_4,T12_1,T12_2,T12_3,T12_4,T13_1,T13_2,T13_3,T13_4,T13_5,T14_1,T14_2,T14_3,T14_4,T15_1,T15_2,T15_3,T16_1,T16_2 subtema
```

## Cómo se organiza

- **Raíz:** programación académica de Fundamentos de Data Warehouse.
- **Primer nivel:** las cuatro unidades.
- **Segundo nivel:** las semanas de cada unidad.
- **Tercer nivel:** cada semana se divide en ramas individuales con sus subtemas y actividades de evaluación.

| Unidad | Semanas | Eje temático |
|---|---:|---|
| I | 1–4 | Fundamentos de Data Warehouse |
| II | 5–8 | Modelado de datos |
| III | 9–12 | Procesos ETL |
| IV | 13–16 | Herramientas y consultas |
