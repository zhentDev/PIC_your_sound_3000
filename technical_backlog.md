# Backlog Técnico y Hoja de Ruta
## Proyecto: PIC your Sound 3000

Este documento traduce los diagramas y notas de la pizarra en un plan técnico estructurado para las próximas 4 semanas. Se divide en análisis arquitectónico y tareas específicas para el equipo de ingenieros.

---

## 1. Análisis Técnico del Diseño de la Pizarra

El diseño de la pizarra muestra un sistema electrónico alimentado por batería que lee música de una memoria, la procesa mediante un microcontrolador y la reproduce a través de un DAC, amplificador y parlante, todo controlado por botones y con indicadores LED.

### Propuestas de Arquitectura de Audio (Alternativas)

Para que el equipo evalúe la viabilidad en la **Semana 1 y 2**, se presentan tres rutas de diseño de hardware:

#### Alternativa A: La más sencilla y rápida (Recomendada para MVP rápido)
*   **Microcontrolador:** Cualquiera (Arduino Nano, ESP32, o un PIC básico).
*   **Audio/Memoria:** Módulo **DFPlayer Mini**. Este módulo tiene lector MicroSD integrado, DAC de 24 bits y un amplificador mono de 3W integrado.
*   **Cómo funciona:** El microcontrolador solo envía comandos seriales sencillos (UART) como "reproducir canción 1", "pausar", o "siguiente". El DFPlayer se conecta directamente al parlante.
*   **Pros:** Cableado mínimo, programación sumamente sencilla, excelente calidad de sonido.
*   **Contras:** Menor control de bajo nivel sobre el flujo de audio digital.

#### Alternativa B: Mayor calidad y control (Ideal para ingenieros de sistemas/electrónica)
*   **Microcontrolador:** **ESP32** (o Raspberry Pi Pico).
*   **Audio:** DAC I2S externo con amplificador integrado (ej. **MAX98357A** de 3.2W).
*   **Memoria:** Módulo lector de tarjetas MicroSD (conectado por SPI) o memoria flash integrada.
*   **Cómo funciona:** El ESP32 lee el archivo digital (.wav o .mp3) de la MicroSD y transmite los datos de audio digital por el bus I2S al DAC MAX98357A, el cual decodifica la señal y la amplifica para el parlante.
*   **Pros:** Muy flexible (permite añadir bluetooth/WiFi en el futuro), audio digital de alta fidelidad, excelente para aprender protocolos industriales (I2S, SPI).
*   **Contras:** Programación del firmware más compleja (manejo de buffers de audio y sistema de archivos FAT).

#### Alternativa C: Enfoque académico estricto (Si se exige usar PIC de Microchip)
*   **Microcontrolador:** **PIC16F / PIC18F** con módulo MSSP (para SPI).
*   **Audio:** DAC discreto por I2C/SPI (ej. MCP4725) o uso de PWM filtrado por hardware + Amplificador operacional o integrado (ej. LM386 o PAM8403).
*   **Memoria:** Memoria Flash SPI o tarjeta SD (comunicación directa por SPI escribiendo driver FAT básico).
*   **Pros:** Máximo aprendizaje a nivel de registros y arquitectura interna de microcontroladores.
*   **Contras:** Desarrollo extremadamente lento del firmware, calidad de audio muy limitada debido a la velocidad de procesamiento del PIC de gama baja y la memoria RAM disponible para buffer de audio.

---

### Sistema de Alimentación (Batería y Regulación)
Según el diagrama de la pizarra, la batería debe alimentar todo el sistema de manera segura.

1.  **Batería:** Celda Li-Po o Li-Ion de 3.7V (ej. celda 18650 o plana para que quepa en el portaretrato).
2.  **Cargador:** Módulo **TP4056** con protección de descarga (entrada Micro-USB o USB-C). Protege la batería de sobrecargas y sobredescargas.
3.  **Regulación de Voltaje:**
    *   Si se usa ESP32 (opera a 3.3V): Regulador LDO de bajo consumo (ej. **AP2112K-3.3** o **HT7333**) para regular de 3.7V-4.2V de la batería a un 3.3V estable.
    *   Si el amplificador de audio o los LEDs requieren 5V: Un convertidor elevador (Boost) como el **MT3608** para subir los 3.7V de la batería a 5V para el audio y LEDs.

---

## 2. Plan de Trabajo de 4 Semanas (Backlog)

Considerando un compromiso de **3 horas semanales por ingeniero**, las tareas deben estar sumamente acotadas y ser realizables en ese bloque de tiempo.

### SEMANA 1: Definición de Requerimientos y Roles (Semana Actual)
*   **Jesus (Gestión):**
    *   [x] Crear estructura de Notion, GitHub y Overleaf.
    *   [ ] Asignar roles a los otros 3 ingenieros en la reunión.
    *   [ ] Establecer la agenda de la reunión y la dinámica del "Cooking Punishment".
*   **Ingeniero A (Hardware - Electrónica):**
    *   [ ] Investigar y comparar la lista de componentes (Baterías 3.7V vs pilas AA, Módulo TP4056, reguladores).
    *   [ ] Buscar disponibilidad y precios locales de los componentes del BOM.
*   **Ingeniero B (Firmware - Programación):**
    *   [ ] Investigar librerías de audio en microcontroladores (ej. librería `Audio.h` para ESP32, o librerías UART para controlar el DFPlayer).
    *   [ ] Definir si la lectura de audio se hará por tarjeta SD en formato FAT32.
*   **Ingeniero C (Mecánica - Diseño 3D):**
    *   [ ] Investigar la técnica **HueForge**: limitaciones de software (filamentos, capas, colores) y requerimientos de espesor para traslúcidos.
    *   [ ] Tomar dimensiones tentativas para el portaretrato (ej. para fotos de 10x15 cm o 13x18 cm).

---

### SEMANA 2: Selección y Diseño Conceptual
*   **Jesus (Gestión):**
    *   [ ] Dirigir la votación del MVP (Alternativa de arquitectura A vs B vs C).
    *   [ ] Consolidar la BOM (Lista de Materiales) en Notion con precios reales y enlaces de compra.
*   **Ingeniero A (Hardware):**
    *   [ ] Diseñar el diagrama esquemático preliminar (conexión del microcontrolador, botones, LEDs, cargador de batería, y DAC/Amplificador).
    *   [ ] Definir el pinout del microcontrolador que se usará.
*   **Ingeniero B (Firmware):**
    *   [ ] Montar el entorno de desarrollo (ej. VS Code con PlatformIO o Arduino IDE) para el micro elegido.
    *   [ ] Escribir un código de prueba para la lectura de botones (con antirrebote/debouncing por software) e indicar el estado con los LEDs.
*   **Ingeniero C (Mecánica):**
    *   [ ] Realizar la primera prueba de impresión HueForge con un diseño simple (ej. logo o silueta fácil).
    *   [ ] Crear un boceto 3D inicial (CAD) de la carcasa externa del portaretrato, ubicando los botones (Prev, Play, Next), la rejilla del parlante y la ranura para insertar la foto.

---

### SEMANA 3: Compras y Prototipado en Protoboard
*   **Jesus (Gestión):**
    *   [ ] Coordinar la compra de los componentes electrónicos seleccionados.
    *   [ ] Monitorear que el equipo cumpla con las 3 horas de trabajo individual.
*   **Ingeniero A (Hardware):**
    *   [ ] Ensamblar el circuito completo en protoboard una vez lleguen los componentes.
    *   [ ] Medir voltajes de alimentación para verificar que los reguladores funcionen correctamente antes de conectar el micro.
*   **Ingeniero B (Firmware):**
    *   [ ] Programar la lógica de reproducción: Play, Pausa, Siguiente y Anterior basada en interrupciones de botones.
    *   [ ] Integrar la lectura de la tarjeta de memoria e inicializar la salida de audio (sea por UART a un DFPlayer o por I2S al MAX98357A).
*   **Ingeniero C (Mecánica):**
    *   [ ] Ajustar el modelo CAD de la carcasa con las dimensiones reales de la protoboard/componentes comprados.
    *   [ ] Diseñar los botones mecánicos impresos en 3D que presionarán los interruptores táctiles de la placa.

---

### SEMANA 4: Integración del MVP y Pruebas
*   **Jesus (Gestión):**
    *   [ ] Evaluar el cumplimiento del MVP. Si algo falla, aplicar la penalización del "Cooking Punishment" según corresponda.
    *   [ ] Documentar el funcionamiento del MVP en un video corto e informe inicial.
*   **Ingeniero A (Hardware):**
    *   [ ] Soldar las conexiones del circuito definitivo en una placa de prototipo (PCB perforada o diseñar una PCB rápida si hay presupuesto/tiempo).
    *   [ ] Asegurar los componentes en la carcasa.
*   **Ingeniero B (Firmware):**
    *   [ ] Optimizar el consumo de batería (ej. poner el microcontrolador en modo "Deep Sleep" cuando no esté reproduciendo música).
    *   [ ] Corregir errores en la reproducción de audio (ej. ruido blanco al iniciar/pausar).
*   **Ingeniero C (Mecánica):**
    *   [ ] Imprimir la carcasa definitiva en 3D.
    *   [ ] Realizar la impresión HueForge del portaretrato personalizado definitivo y ensamblar todo el conjunto físico.
