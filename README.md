# 🌄 Terreno Sinusoidal 3D Paramétrico

![Vista previa del terreno](terreno.png)

**Visualización interactiva para el estudio de invariantes topológicos en arquitectura.**

Esta herramienta permite explorar una superficie generada por funciones sinusoidales, con controles en tiempo real para modificar sus propiedades geométricas. Está diseñada como apoyo para análisis y experimentación de las formas 3D matemáticas aplicadas a la arquitectura."*.

🔗 **Ver demo online:** [https://ayalapjavier.github.io/terreno-parametrico-3d/](https://ayalapjavier.github.io/terreno-parametrico-3d/)

---

## 🧠 **Concepto**

La superficie responde a la ecuación:

`y = A · sin(fx · x + t) · cos(fy · z + 0.7t)`

Donde:
- **`A`**: Amplitud (altura máxima de las ondas)
- **`fx`**: Frecuencia en el eje X (largo)
- **`fy`**: Frecuencia en el eje Z (profundidad)
- **`t`**: Tiempo (anima la onda)

---

## 🎮 **Controles interactivos**

| Control | Rango | Descripción |
|---------|-------|-------------|
| **Frec X (largo)** | 0.2 – 2.0 | Densidad de ondas en dirección X |
| **Frec Z (profundidad)** | 0.2 – 2.0 | Densidad de ondas en dirección Z |
| **Amplitud (altura)** | 0.5 – 10.0 | Escala vertical de las ondas |
| **Onda** | 0.0 – 2.0 | Velocidad base de la animación |
| **Turntable** | -10 – 10 | Rotación continua del modelo (negativo = horario, positivo = antihorario) |
| **Esc X (largo)** | 0.5 – 2.0 | Estiramiento del modelo en el eje X |
| **Esc Y (ancho)** | 0.5 – 2.0 | Estiramiento del modelo en el eje Z (profundidad) |
| **Wave Speed** | 0 – 10 | Multiplicador de la velocidad de onda (0 = estático) |

---

## 🔪 **Corte y sección**

Activa el modo **"Corte"** para analizar secciones del terreno en los tres ejes. Al activarlo:
- Se pausa la animación y la rotación automática.
- Aparecen planos semitransparentes que podés deslizar para ver el interior del modelo.
- La superficie se recorta en tiempo real, permitiendo un análisis detallado de la forma.

---

## 🏛️ **Aplicación en investigación de invariantes**

Este visualizador es una herramienta para:
- Verificar cómo variaciones paramétricas continuas generan familias de formas.
- Visualizar el concepto de **invariante** (por ejemplo, la continuidad de la superficie bajo cambios de frecuencia o escala).
- Explorar cortes arquitectónicos de manera interactiva, similar a los planos de sección en un proyecto.

---

## 🛠️ **Tecnologías utilizadas**

- [Three.js](https://threejs.org/) – renderizado 3D en el navegador
- HTML5 / CSS3 / JavaScript (ES6)
- Desarrollado con la asistencia de **DeepSeek** (alias **LOC**)

---

## 📥 **Cómo usarlo localmente**

1. Clona el repositorio:
   ```bash
   git clone https://github.com/ayalapjavier/terreno-parametrico-3d.git
