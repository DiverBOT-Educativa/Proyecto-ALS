<div align="center">

# 🧱 LEGO Sorter Machine
### Sistema automatizado de clasificación y ordenación de piezas LEGO

[![Estado del Proyecto](https://shields.io)]()
[![Licencia](https://shields.io)](LICENSE)
[![Python](https://shields.io)]()
[![Hardware](https://shields.io)]()

<p align="center">
  <a href="#-descripción">Descripción</a> •
  <a href="#-características">Características</a> •
  <a href="#-arquitectura-del-sistema">Arquitectura</a> •
  <a href="#-tecnologías-utilizadas">Tecnologías</a> •
  <a href="#-instalación-y-uso">Instalación</a> •
  <a href="#-equipo">Equipo</a>
</p>

<!-- Sustituye este enlace por una foto o GIF real de vuestra máquina cuando lo tengáis -->
<img src="https://placeholder.com" alt="Demo de la máquina LEGO" width="800"/>

</div>

---

## 📖 Descripción

Este proyecto consiste en el diseño, construcción y programación de una máquina capaz de **identificar, clasificar y ordenar piezas LEGO** de forma autónoma. 

El sistema combina mecánica de precisión (cintas transportadoras y tolvas), visión artificial e inteligencia artificial para separar las piezas según su **[color / forma / referencia]** y depositarlas en sus respectivos compartimentos sin intervención humana.

---

## ✨ Características

* **Alimentación continua:** Tolva vibratoria / cinta escalonada que separa las piezas de una en una.
* **Visión Artificial en tiempo real:** Captura de imágenes con iluminación controlada para evitar reflejos en el plástico.
* **Clasificación inteligente:** Modelo de Machine Learning entrenado para reconocer distintas categorías de piezas.
* **Mecanismo de desvío:** Sistema de compuertas / servomotores rápidos que dirigen cada pieza a su contenedor final.
* **Interfaz de monitorización:** Panel de control con estadísticas de piezas clasificadas por minuto y precisión.

---

## ⚙️ Arquitectura del Sistema

El flujo de trabajo de la máquina se divide en 4 etapas principales:

1. **Separación:** Las piezas caen desde la tolva principal hacia la cinta transportadora de inspección.
2. **Captura:** Un sensor detecta el paso de la pieza y activa la cámara.
3. **Procesamiento:** El algoritmo analiza la imagen y decide a qué categoría pertenece.
4. **Actuación:** El microcontrolador recibe la orden y mueve el desviador hacia el cajón correspondiente.

```text
[ Tolva ] ──▶ [ Cinta Transportadora ] ──▶ [ Cámara + IA ] ──▶ [ Servos / Clasificador ] ──▶ [ Cajas ]
```

---

## 🛠️ Tecnologías Utilizadas

### Hardware
* **Controlador principal:** [Ej. Raspberry Pi 4 / ESP32 / Arduino Mega]
* **Actuadores:** [Ej. Servomotores SG90, Motores paso a paso NEMA 17]
* **Sensores:** [Ej. Cámara Pi Camera V2, Sensor infrarrojo de barrera]
* **Estructura:** [Ej. Piezas impresas en 3D (PLA), perfilería de aluminio]

### Software
* **Lenguaje:** [Ej. Python / C++]
* **Visión Artificial e IA:** [Ej. OpenCV, TensorFlow / PyTorch / YOLO]
* **Comunicación:** [Ej. Serial UART / MQTT]

---

## 🚀 Instalación y Uso

Sigue estos pasos para replicar el entorno de software en tu máquina local:

### 1. Clonar el repositorio
```bash
git clone https://github.com[tu-usuario]/[nombre-del-repositorio].git
cd [nombre-del-repositorio]
```

### 2. Instalar dependencias
```bash
pip install -r requirements.txt
```

### 3. Ejecutar el sistema principal
```bash
python main.py
```

---

## 📂 Estructura del Repositorio

```text
├── 📁 cad/                 # Archivos STL y diseños 3D de la estructura
├── 📁 firmware/            # Código para Arduino / ESP32 (control de motores)
├── 📁 vision_ia/           # Scripts de entrenamiento y modelos de reconocimiento
├── 📁 docs/                # Esquemas eléctricos, fotos y documentación extra
├── 📄 main.py              # Script principal de ejecución
├── 📄 requirements.txt     # Librerías necesarias de Python
└── 📄 README.md            # Documentación del proyecto
```

---

## 👥 Equipo

Proyecto desarrollado con ❤️ por:

| Miembro | Rol Principal | GitHub |
| :--- | :--- | :--- |
| **[Nombre Integrante 1]** | Diseño Mecánico e Impresión 3D | [@usuario1](https://github.com) |
| **[Nombre Integrante 2]** | Electrónica y Control de Motores | [@usuario2](https://github.com) |
| **[Nombre Integrante 3]** | Visión Artificial e IA | [@usuario3](https://github.com) |
| **[Nombre Integrante 4]** | Integración de Software y Documentación | [@usuario4](https://github.com) |

---

## 📄 Licencia

Este proyecto está bajo la Licencia **[MIT / GPL-3.0]** - mira el archivo [LICENSE](LICENSE) para más detalles.
