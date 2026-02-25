# ⚡ ElectroFactura - Gestión de Facturación Eléctrica
## 📋 Descripción del Proyecto
**ElectroFactura** es una aplicación de escritorio desarrollada en JavaFX diseñada para la gestión integral de clientes y la emisión de facturas de consumo eléctrico.

El sistema permite calcular automáticamente los importes basándose en tramos horarios (Punta, Llano, Valle), generar informes visuales y exportar documentos en PDF listos para imprimir.

---

## 🚀 Características Principales

* **👥 Gestión de Clientes (CRUD):** Altas, bajas y modificaciones con validación de NIF.
* **💡 Facturación Inteligente:** Cálculo automático de costes según discriminación horaria.
* **📊 Análisis de Datos:** Gráficos interactivos para visualizar el consumo.
* **📄 Exportación PDF:** Generación de facturas profesionales.
* **📘 Ayuda Integrada:** Manual de usuario y guías paso a paso dentro de la aplicación.

---

## 📚 Documentación

Este proyecto cuenta con documentación detallada para usuarios y desarrolladores:

### 🛠️ [Manual Técnico y del Desarrollador](./MANUAL_DESARROLLADOR.md)
Consulta este documento para ver:
* Diagramas Entidad-Relación (Base de Datos).
* Estructura del proyecto.
* Requisitos de instalación.
* Diccionario de datos.

### 🎓 Manual de Usuario
El manual de uso está integrado en la propia aplicación (Pestaña "Ayuda" y "Manual Usuario").

---

## 🔧 Requisitos Técnicos

* **JDK:** Versión 17 o superior.
* **IDE Recomendado:** IntelliJ IDEA.
* **Base de Datos:** SQLite (incluida/autoconfigurable).

---

## ▶️ Ejecución Rápida

Para lanzar la aplicación desde la terminal:

```bash
./gradlew run