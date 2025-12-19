# ProjectPlanning - Sistema de Gestión de Procesos (Bonita BPM) 🚀

Este repositorio contiene la lógica de procesos de negocio (BPM) y el Modelo de Datos de Negocio (BDM) desarrollados en **Bonita Studio**. Es el corazón que orquestador el ciclo de vida de los proyectos en todo el ecosistema.

## 🌐 El Ecosistema Completo

El proyecto se divide en 4 componentes principales que trabajan de forma sincronizada:

1.  **Frontend (Next.js)**: Interfaz intuitiva donde el usuario interactúa con los dashboards y proyectos.
2.  **Backend Proxy (FastAPI)**: El orquestador técnico. Traduce las necesidades del frontend en acciones para la Cloud API y Bonita.
3.  **API Cloud (Persistence)**: Nuestra fuente de verdad. Almacena los datos en PostgreSQL.
4.  **Bonita BPM (Este Repo)**: Motor de flujos que asegura que el proyecto pase por las etapas correctas (Aprobación, Financiamiento, etc.).

---

## 🔄 Flujo de Trabajo (End-to-End)

A continuación se detalla cómo fluye la información a través de los sistemas:

```mermaid
graph TD
    A[Frontend: Usuario crea Proyecto] --> B[Proxy API: Recibe y Valida]
    B --> C[Cloud API: Guarda en DB]
    C --> D[Bonita BPM: Inicia Proceso]
    D -- "Cambio de Estado" --> B
    B -- "Notifica" --> A
```

### 1. Creación e Inicio
Cuando un usuario crea un proyecto en el **Frontend**, el **Proxy** se asegura de darlo de alta en la **Cloud API** para tener un ID real. Inmediatamente después, le pide a **Bonita** que inicie una instancia del proceso de planificación.

### 2. Gestión de Estados
**Bonita** controla en qué estado se encuentra el proyecto (ej: `borrador` -> `en_planificacion`). El **Proxy** consulta constantemente a Bonita para saber qué tareas están pendientes y qué formulario debe mostrar el Frontend.

### 3. Orquestación Atómica
Si algo falla en **Bonita**, el **Proxy** se encarga de hacer un "rollback" en la **Cloud API**, asegurando que no existan datos inconsistentes en el sistema.

---

## 📂 Contenido del Repositorio

-   `/app`: Definición de la aplicación de Bonita (recursos, páginas).
-   `/bdm`: Business Data Model (Definición de las entidades dentro de Bonita).
-   `pom.xml`: Configuración de dependencias del proyecto.

---

## 🛠️ Herramientas Utilizadas

-   **Bonita Studio 2023.1+**
-   **Java 11+**
-   **Maven**

---
*Este proyecto es el motor de reglas que permite que la planificación de proyectos sea robusta, trazable y escalable.*
