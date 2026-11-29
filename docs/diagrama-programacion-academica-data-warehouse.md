# Programación académica: Fundamentos de Data Warehouse

Diagrama de las 16 semanas, organizado en cuatro unidades de cuatro semanas cada una. Cada semana muestra su tema principal y los subtemas centrales.

> **Nota de organización:** La semana 15 corresponde a la VIII Jornada de Exposición de Productos Académicos y VII Feria de Investigación Formativa. La semana 16 reúne el consolidado de la evaluación permanente 4 y el examen final. El examen sustitutorio de la semana 17 no se incluye porque el diagrama solicitado comprende 16 semanas.

```mermaid
flowchart TB
    A["PROGRAMACIÓN ACADÉMICA<br/>FUNDAMENTOS DE DATA WAREHOUSE"]

    subgraph U1["UNIDAD I · FUNDAMENTOS DE DATA WAREHOUSE"]
        direction TB
        S1["SEMANA 1<br/><b>Lineamientos generales del curso</b><br/>• Presentación del sílabo<br/>• Explicación del curso<br/>• Lineamientos y metodología"]
        S2["SEMANA 2<br/><b>Conceptos fundamentales de Data Warehouse</b><br/>• Definición de Data Warehouse<br/>• Diferencias entre OLTP y Data Warehouse<br/>• Importancia para el análisis de datos<br/>• Arquitectura básica de un DWH"]
        S3["SEMANA 3<br/><b>Modelos y arquitecturas de Data Warehouse</b><br/>• Modelo estrella<br/>• Modelo copo de nieve<br/>• Arquitecturas OLAP<br/>• Diseño dimensional desde datos transaccionales"]
        S4["SEMANA 4<br/><b>Data Lake y Data Warehouse</b><br/>• Conceptos y características<br/>• Diferencias entre ambos enfoques<br/>• Casos de uso y criterios de elección<br/>• Comparación de implementaciones<br/>• Consolidado de evaluación permanente 1"]
        S1 --> S2 --> S3 --> S4
    end

    subgraph U2["UNIDAD II · MODELADO DE DATOS"]
        direction TB
        S5["SEMANA 5<br/><b>Normalización y desnormalización</b><br/>• Conceptos de normalización<br/>• Desnormalización en almacenes de datos<br/>• Conversión de modelos normalizados"]
        S6["SEMANA 6<br/><b>Almacenamiento y particionamiento</b><br/>• Estrategias de almacenamiento<br/>• Técnicas de particionamiento<br/>• Impacto en el rendimiento<br/>• Consultas para evaluar rendimiento"]
        S7["SEMANA 7<br/><b>Modelado dimensional</b><br/>• Tablas de hechos y dimensiones<br/>• Definición de granularidad<br/>• Jerarquías dimensionales<br/>• Casos de ventas e inventario"]
        S8["SEMANA 8<br/><b>Introducción a OLAP y cubos</b><br/>• Fundamentos de OLAP<br/>• Diseño de cubos multidimensionales<br/>• Optimización de cubos<br/>• Implementación con herramientas tecnológicas<br/>• Consolidado de evaluación permanente 2<br/>• Examen parcial"]
        S5 --> S6 --> S7 --> S8
    end

    subgraph U3["UNIDAD III · PROCESOS ETL"]
        direction TB
        S9["SEMANA 9<br/><b>Fundamentos de procesos ETL</b><br/>• Extracción, transformación y carga<br/>• Flujo de un proceso ETL<br/>• Herramientas y mejores prácticas<br/>• Diagramación de un proceso ETL"]
        S10["SEMANA 10<br/><b>Herramientas ETL y enfoque ELT</b><br/>• Comparación ETL y ELT<br/>• Extracción, carga y transformación<br/>• Herramientas de integración de datos<br/>• Configuración y ejecución de un flujo"]
        S11["SEMANA 11<br/><b>Seguridad en Data Warehouse</b><br/>• Seguridad y protección de datos<br/>• Gestión de accesos y permisos<br/>• Enmascaramiento de datos<br/>• Políticas de seguridad en entornos de negocio"]
        S12["SEMANA 12<br/><b>Auditoría y cumplimiento</b><br/>• Auditorías en entornos Data Warehouse<br/>• Cumplimiento y controles<br/>• Revisión de casos de estudio<br/>• Consolidado de evaluación permanente 3"]
        S9 --> S10 --> S11 --> S12
    end

    subgraph U4["UNIDAD IV · HERRAMIENTAS Y CONSULTAS"]
        direction TB
        S13["SEMANA 13<br/><b>Big Data y Data Warehouse</b><br/>• Integración de Big Data con DWH<br/>• Ecosistema Hadoop<br/>• Procesamiento con Apache Spark<br/>• Procesamiento de grandes volúmenes<br/>• Carga de datos en un DWH"]
        S14["SEMANA 14<br/><b>Herramientas de visualización y Business Intelligence</b><br/>• Fundamentos de visualización y BI<br/>• Power BI<br/>• Tableau<br/>• Reportes interactivos conectados a un DWH"]
        S15["SEMANA 15<br/><b>Exposición de productos académicos</b><br/>• VIII Jornada de Exposición de Productos Académicos<br/>• VII Feria de Investigación Formativa<br/>• Presentación de proyectos y resultados"]
        S16["SEMANA 16<br/><b>Cierre y evaluación final</b><br/>• Consolidado de evaluación permanente 4<br/>• Examen final"]
        S13 --> S14 --> S15 --> S16
    end

    A --> S1
    S4 --> S5
    S8 --> S9
    S12 --> S13

    classDef encabezado fill:#172554,color:#ffffff,stroke:#1e40af,stroke-width:2px
    classDef semana fill:#eff6ff,color:#172554,stroke:#3b82f6,stroke-width:1px
    class A encabezado
    class S1,S2,S3,S4,S5,S6,S7,S8,S9,S10,S11,S12,S13,S14,S15,S16 semana
```

## Distribución por unidades

| Unidad | Semanas | Eje temático |
|---|---:|---|
| I | 1–4 | Fundamentos de Data Warehouse |
| II | 5–8 | Modelado de datos |
| III | 9–12 | Procesos ETL |
| IV | 13–16 | Herramientas y consultas |

