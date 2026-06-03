# 🎵 CHIPSET — Sintetizador de Audio Polifónico y Multitimbre

> Sintetizador de audio digital implementado en Python con filtrado IIR dinámico, síntesis cromática y control de tempo en tiempo real.

**Proyecto Final — Procesamiento de Señales Digitales | Grupo 02 | Semestre 2026-2**  
Martínez Jiménez Alejandro · Méndez Galicia Axel Gael · Ríos Valdés Oscar

---

## ¿Qué es CHIPSET?

CHIPSET es un sintetizador polifónico y multitimbre que aplica conceptos fundamentales de DSP (Digital Signal Processing) para generar, filtrar y mezclar hasta **cuatro pistas musicales independientes** de forma simultánea. Opera sobre una **escala cromática completa de dos octavas** (C3–C5) e incluye herramientas de análisis espectral para visualizar el comportamiento de las ondas en tiempo real.

Diseñado para ejecutarse directamente en **Google Colab** sin ninguna configuración adicional.

---

## Arquitectura del sistema

El proyecto se organiza en cinco módulos independientes, cada uno encapsulado en su propia celda del notebook:

| Módulo | Responsabilidad |
|---|---|
| `Oscillator` | Genera formas de onda discretas: senoidal, cuadrada, sierra, triangular, piano |
| `IIRFilter` | Filtro Butterworth 2° orden con frecuencia de corte `fc` dinámica |
| `Track` | Pista completa: secuencia de notas, forma de onda, ganancia, mute/solo |
| `Mixer` | Mezcla lineal `y[n] = Σ Aᵢ·xᵢ[n]` + normalización anti-clipping (soft-limiter tanh) |
| `Synthesizer` | Orquesta todo: renderiza audio, genera visualizaciones y descarga WAV |

---

## Características principales

- **5 osciladores digitales:** Senoidal, Cuadrada, Sierra, Triangular y Piano (con envolvente exponencial).
- **Filtro IIR Butterworth de 2° orden** con recálculo dinámico de coeficientes por transformación bilineal. Preserva el vector de condiciones iniciales (`zi`) entre actualizaciones para eliminar transitorios audibles.
- **Escala cromática completa** de C3 (130.81 Hz) a C5 (523.25 Hz), incluyendo sostenidos y bemoles enarmónicos (25 alturas únicas).
- **Mezclador de 4 pistas** con normalización anti-clipping basada en soft-limiting hiperbólico (`tanh`, α = 0.85).
- **Control de tempo (BPM)** con cálculo de duración adaptativa por pista.
- **Análisis espectral:** osciloscopio en el dominio del tiempo + espectro FFT con ventana de Hann.
- **Panel de control interactivo** construido con `ipywidgets`.
- **Reproductor integrado** con `IPython.display.Audio` directamente en el notebook.

---

## Fundamentos DSP implementados

### Osciladores y fase acumulada
La fase instantánea se preserva entre bloques para garantizar la continuidad de la señal:

```
φ[n] = 2π · f · n / Fs + φ₀
```

### Filtro IIR Butterworth
Función de transferencia en dominio Z con coeficientes recalculados mediante transformación bilineal:

```
H(z) = (b₀ + b₁z⁻¹ + b₂z⁻²) / (1 + a₁z⁻¹ + a₂z⁻²)
```

Atenuación de −3 dB en `fc` y −40 dB/década tras el corte.

### Soft-Limiting anti-clipping
```
salida[n] = tanh(y[n] / α) · α        (α = 0.85)
```

Para amplitudes pequeñas `tanh(x) ≈ x`, operando de forma completamente lineal.

### Análisis espectral (FFT + Hann)
```
w[n] = 0.5 · (1 − cos(2πn / (N−1)))
|X(f)|_dB = 20 · log₁₀ ( |RFFT(x[n]·w[n])| / (N/2) + 10⁻⁶ )
```

---

## Instalación y uso

### Requisitos

```
numpy
scipy
matplotlib
ipywidgets
IPython
```

### Ejecutar en Google Colab

1. Abre [Google Colab](https://colab.research.google.com/).
2. Sube el archivo `main.ipynb` o ábrelo desde tu Google Drive.
3. Ejecuta las celdas en orden (Celda 1 → Celda 5).
4. En la Celda 5 aparecerá el panel de control interactivo.

### Ejecutar localmente

```bash
pip install numpy scipy matplotlib ipywidgets jupyter
jupyter notebook main.ipynb
```

---

## Panel de control

| Widget | Función |
|---|---|
| `fc_slider` | Frecuencia de corte del filtro IIR global (200 Hz – 5,000 Hz) |
| `bpm_slider` | Tempo de reproducción (40 – 240 BPM) |
| `p1_check … p4_check` | Activa/silencia cada pista independientemente |
| `t1_drop … t4_drop` | Selecciona la forma de onda de cada pista |
| `p1_text … p4_text` | Secuencia de notas por pista (ej. `C4, E4, G4, C5`) |

### Formato de notas
Las notas se introducen separadas por comas usando la notación científica estándar. Se admiten sostenidos (`#`) y bemoles (`B`):

```
C4, D4, E4, F4, G4, A4, B4, C5
C#4, DB4, D#4, EB4, F#4, GB4, G#4, AB4
```

Si se introduce una nota inválida, el sistema usa `C4` como valor de respaldo para evitar errores.

---

## Estructura del repositorio

```
chipset/
├── main.ipynb                          # Notebook principal ejecutable
├── PresentaciónProyectoFinal.pdf       # Diapositivas de presentación
├── ProyectoFinal_PDS.pdf               # Artículo técnico completo
├── README.md
└── LICENSE
```

---

## Resultados verificados

| fc (Hz) | b0 | b1 | b2 | a1 | a2 |
|---|---|---|---|---|---|
| 500 | 0.001199 | 0.002399 | 0.001199 | −1.8912 | 0.8960 |
| 1000 | 0.004641 | 0.009282 | 0.004641 | −1.7827 | 0.8012 |
| 2000 | 0.017462 | 0.034924 | 0.017462 | −1.5663 | 0.6361 |
| 3000 | 0.037170 | 0.074340 | 0.037170 | −1.3512 | 0.5059 |
| 4000 | 0.063855 | 0.127710 | 0.063855 | −1.1499 | 0.4055 |
| 5000 | 0.098531 | 0.197062 | 0.098531 | −0.9426 | 0.3366 |

Verificado: atenuación exacta de −3 dB en `fc`, pendiente de −40 dB/década, y ganancia unitaria en DC (`b₀ + b₁ + b₂ = 1 + a₁ + a₂`).

---

## Tecnologías

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)
![NumPy](https://img.shields.io/badge/NumPy-1.21%2B-013243?logo=numpy)
![SciPy](https://img.shields.io/badge/SciPy-1.7%2B-8CAAE6?logo=scipy)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter)
![Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab)

---

## Licencia

Este proyecto se distribuye bajo la licencia **MIT**. Consulta el archivo [LICENSE](LICENSE) para más detalles.
