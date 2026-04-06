# 📊 Validador de Prospectos - Win Negocios

Esta herramienta interactiva fue diseñada en Power BI para optimizar la prospección comercial. Su función principal es servir como filtro crítico para el equipo de Win Empresas, permitiéndoles validar en tiempo real si un prospecto ya es cliente de Win Negocios, evitando así conflictos de contacto y duplicidad en la gestión de cuentas.

---

## 🚀 Demo Interactiva
Accede al reporte en vivo y utiliza los siguientes casos de prueba para validar la lógica de negocio:

<a href="https://app.powerbi.com/view?r=eyJrIjoiM2FiZjg4NTktZGYwYS00YTdmLWIzYTAtZDRhMmFmZWRjNDcwIiwidCI6Ijc1MDRlMzE4LThlMWUtNGQ1NS1iZmZkLTg3NWI0ZGVlODI2MCIsImMiOjR9" target="_blank">
  <img src="https://img.shields.io/badge/Power_BI-Abrir_Reporte_Interactivo-yellow?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI Report">
</a>

* 🧪 **Prueba 1 (Disponible):** Escribe `12345678900`
* 🧪 **Prueba 2 (Ya es Cliente):** Escribe `12345678911` *(Simula estado Instalado)*

---

## 🛠️ Tecnologías Utilizadas
* **Business Intelligence:** Power BI Desktop.
* **Lenguajes:** DAX (Data Analysis Expressions) para lógica compleja y Power Query (M) para ETL.
* **Almacenamiento:** Excel como base de datos local.
* **Visuals:** Text Filter para búsquedas dinámicas.

---

## 🧩 Desafíos Técnicos y Soluciones

### 1. Lógica de Estados Mixtos (Integridad de Datos)
Se identificó que un mismo RUC podía tener múltiples registros (ej. un servicio "Anulado" y otro "Instalado").
* **Solución:** Se implementó una lógica de conteo mediante `CALCULATE` y `COUNTROWS`. Si el conteo de filas con estado **"INSTALADO"** es mayor a 0, el sistema prioriza este estado sobre cualquier historial de anulaciones.

### 2. Control de Entrada de Datos (Data Validation)
Para prevenir errores en las consultas y asegurar que solo se procesen identificadores válidos (RUC):
* **Solución:** Se integró una validación de longitud de caracteres mediante la función LEN. Si el input no cumple estrictamente con los 11 dígitos, la medida DAX detiene el proceso de búsqueda y devuelve una alerta visual dinámica al usuario, evitando falsos negativos en la disponibilidad.

---

## 📂 Estructura del Repositorio
* `📁 Data`: Origen de datos (Excel) y muestras para pruebas.
* `📁 Screenshots`: Capturas del dashboard en diferentes estados de validación.
* `📁 Scripts`: Fórmulas DAX documentadas.
* `📄 Proyecto_Win_Negocios.pbix`: Archivo fuente de Power BI.

---
## 🛡️ Ética Corporativa y Confidencialidad (Disclaimer)

Este repositorio ha sido desarrollado bajo estrictos principios de **protección de información y ética de datos**. Es fundamental resaltar que el objetivo de este proyecto es puramente demostrativo de habilidades técnicas, sin comprometer la integridad de ninguna organización.

| Aspecto Protegido | Medida Implementada | Propósito de Seguridad |
| :--- | :--- | :--- |
| **Datos de Clientes** | 🔄 **Generación Ficticia** | Todos los RUCs/DNIs, nombres y estados son 100% simulados y aleatorios. |
| **Arquitectura de Datos** | 🧹 **Simplificación Estructural** | Se han eliminado cabeceras, columnas no críticas y renombrado campos originales. |
| **Confidencialidad** | 🚫 **Anonimización Total** | No existe posibilidad de rastreo o ingeniería inversa hacia procesos reales de la organización. |

> **Nota Final:** Este proyecto se presenta como un caso de estudio educativo para demostrar competencia en **DAX** y **Power BI**, garantizando que ninguna información sensible o corporativa real ha sido expuesta.

---
## ⚙️ Instalación y Configuración
1. Descarga el archivo `.pbix` de la raíz del repositorio.
2. Si el reporte solicita la fuente de datos, vincula el archivo Excel ubicado en la carpeta `/Data`.
3. ¡Listo! Ya puedes ejecutar consultas en el buscador de texto.