# Estructura y Plantillas de Notion & GitHub/Overleaf
## Proyecto: PIC your Sound 3000

Este documento contiene la estructura y plantillas recomendadas para que las repliques en tu **Notion**, tu repositorio de **GitHub** y tu documento de **Overleaf**. Como gestor del proyecto, esto te permitirá mantener al equipo alineado, hacer seguimiento a los compromisos de 3 horas semanales y registrar las votaciones de MVP y penalizaciones.

---

## 1. Estructura del Repositorio de GitHub

El repositorio en GitHub será la única fuente de verdad para el código, los esquemáticos y los modelos 3D. Te recomendamos la siguiente estructura para el repositorio:

```text
pic-your-sound-3000/ (Rama principal)
│
├── 📁 docs/                        # Minutas de reunión en Markdown, enlaces a Overleaf y planificación.
│
├── 📁 hardware/                    # Diseños de PCB (KiCad/Altium), esquemáticos y lista de componentes (BOM).
│
├── 📁 mechanical/                  # Modelos CAD (.STEP/.STL) y archivos HueForge.
│
├── 📁 firmware/                    # Código fuente del microcontrolador (C/C++ o Python).
│
├── 📁 assets/                      # Audios de prueba (.wav, .mp3) y recursos gráficos.
│
└── README.md                       # Documentación general de inicio del repositorio.
```


---

## 2. Bases de Datos Clave en Notion

Te recomendamos crear **4 bases de datos principales** interrelacionadas en tu página principal de Notion.

### A. Base de Datos: 📋 Tareas del Proyecto (Sprint Backlog)
Para asignar y medir el avance de las actividades de los 4 ingenieros.

*   **Propiedades:**
    *   `Nombre de la Tarea` (Título)
    *   `Responsable` (Persona - Ingeniero 1, 2, 3 o Jesus)
    *   `Estado` (Select: *Backlog*, *Por hacer*, *En progreso*, *En revisión*, *Completado*)
    *   `Prioridad` (Select: *Alta*, *Media*, *Baja*)
    *   `Semana/Sprint` (Select: *Semana 1*, *Semana 2*, *Semana 3*, etc.)
    *   `Área` (Select: *Gestión*, *Hardware*, *Firmware*, *Mecánica/3D*)
    *   `Horas Estimadas` (Number - ej. 1, 2, 3 horas)
    *   `Horas Reales` (Number)
    *   `Entregable / Link GitHub (o Overleaf)` (URL)

### B. Base de Datos: 📅 Minutas de Reunión
Para registrar los acuerdos de las reuniones semanales (Lunes o Martes).

*   **Propiedades:**
    *   `Título` (Título - ej. *Reunión Semanal - 2026-06-02*)
    *   `Fecha` (Date)
    *   `Asistentes` (Multi-select)
    *   `Cumplimiento 3h/sem` (Checkbox o Multi-select de quiénes cumplieron)
    *   `Estado del MVP` (Select: *Ideación*, *Definición*, *Votación*, *Aprobado*)

### C. Base de Datos: 🛒 Lista de Materiales (BOM)
Para llevar el control de los componentes necesarios identificados en la pizarra.

*   **Propiedades:**
    *   `Componente` (Título)
    *   `Categoría` (Select: *Microcontrolador*, *Audio/DAC*, *Alimentación/Batería*, *Mecánica/3D*, *Pasivos/Conectores*)
    *   `Cantidad` (Number)
    *   `Estado` (Select: *Por cotizar*, *Comprado*, *En camino*, *En stock*)
    *   `Precio Estimado (USD/COP)` (Number)
    *   `Link de Compra / Datasheet` (URL)
    *   `Responsable de compra` (Persona)

### D. Base de Datos: 💡 Biblioteca de Referencias
Para guardar tutoriales de HueForge, librerías de audio para el micro, etc.

*   **Propiedades:**
    *   `Nombre del Recurso` (Título)
    *   `Tipo` (Select: *Tutorial*, *Librería Código*, *Hoja de Datos*, *Inspiración Diseño*)
    *   `Link` (URL)
    *   `Descripción` (Text)

---

## 3. Plantillas de Contenido para Notion

Copia y pega este contenido en las plantillas de Notion para automatizar la creación de páginas.

### Plantilla: 📝 Minuta de Reunión Semanal (Semana X)
*Crea una plantilla en tu base de datos de Minutas y pega este formato:*

```markdown
# 📅 Minuta de Reunión Semanal: [Semana X]
**Fecha:** [Fecha] | **Hora:** [Hora] | **Líder de Reunión:** Jesus

---

## 👥 Asistencia y Compromiso
*El equipo tiene un compromiso mínimo de 3 horas por semana por integrante.*

| Integrante | Rol | Asistió (Sí/No) | Cumplió 3 horas semanales (Sí/No) | Notas de Avance |
| :--- | :--- | :---: | :---: | :--- |
| **Jesus** | Gestión y Admin | | | Setup de Notion, GitHub y Overleaf. |
| **Ingeniero 2** | [Rol] | | | |
| **Ingeniero 3** | [Rol] | | | |
| **Ingeniero 4** | [Rol] | | | |

---

## 🎯 Votación del MVP (Minimum Viable Product)
*Espacio para consolidar la votación y alineación de los requerimientos básicos del portaretrato.*

- **Opción A (HueForge + Audio Básico):** Retrato 3D impreso con HueForge, reproducción de audio con botones (Prev, Play, Next), batería integrada.
- **Opción B (Pantalla de Video):** Pantalla LCD para reproducir video y audio (Más compleja).
- **Opción C (Foto Simple + Audio):** Portaretrato de acrílico/madera clásico, componentes electrónicos de audio ocultos.

**Resultado de la votación:**
*   [ ] **Ganador:** [Opción Ganadora]
*   **Notas:** [Detalles sobre las especificaciones acordadas para el MVP]

---

## 🍳 Registro de Penalizaciones ("Cooking Punishment")
*Para mantener al equipo motivado y responsable con sus tareas.*

- **Incumplimiento detectado:** [Nombre de quien no cumplió sus tareas o las 3 horas de la semana pasada]
- **Penalización acordada:** Cocinar para el equipo en la próxima sesión de trabajo / integración.
- **Fecha de cumplimiento de la penalización:** [Fecha]

---

## 📋 Temas Tratados en la Reunión
1. Revisión de tareas de la semana anterior.
2. Resultados de las investigaciones individuales (Microcontrolador, Audio/DAC, Batería, HueForge).
3. Planificación de la siguiente semana y asignación de tareas.

---

## 🚀 Siguientes Pasos (Próxima Semana)
*Listar las tareas prioritarias que se moverán al sprint/tablero de tareas.*

- [ ] **[Responsable]** Tarea 1...
- [ ] **[Responsable]** Tarea 2...
```

---

### Plantilla: 📌 Ficha de Componente Electrónico (BOM)
*Crea una plantilla para la base de datos de Lista de Materiales (BOM):*

```markdown
# 🔍 Ficha de Componente: [Nombre]

## 📊 Especificaciones Técnicas Básicas
- **Voltaje de Operación:** [Ej. 3.3V / 5V]
- **Consumo de Corriente:** [Ej. 50mA promedio]
- **Interfaz de Comunicación:** [Ej. I2C, SPI, UART, PWM, I2S]
- **Dimensiones Físicas:** [Ej. 20mm x 30mm]

## 📎 Recursos y Documentación
- **Datasheet Oficial:** [Pegar enlace al PDF]
- **Librería de Código recomendada:** [Pegar enlace a Github/Librería]
- **Esquema de Pines (Pinout):**
  *(Puedes arrastrar aquí una imagen del pinout para fácil referencia)*

## 🛒 Información de Compra
- **Proveedor:** [Ej. MercadoLibre, Amazon, Tienda Local]
- **Precio unitario:** $______
- **Alternativa / Reemplazo:** [Ej. Si no hay ESP32-WROOM, usar ESP32-WROVER]
```
