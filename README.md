# Simulador-Interactivo-Automvil con Amortiguamiento
# Simulador Interactivo — Automóvil con Amortiguamiento

## ¿Qué es?

Simulador web interactivo para resolver **ecuaciones diferenciales de segundo orden** del modelo dinámico de un automóvil con amortiguamiento:

```
m·x'' + c·x' + k·x = F₀·e^(-γt)
```

**Método numérico:** Runge-Kutta 4to orden (RK4)  
**Interfaz:** HTML5 + Canvas (sin dependencias externas)

---

## Cómo usar

1. **Abre el archivo** `simulador_ode_interactivo.html` en cualquier navegador
2. **Ajusta los parámetros** con los sliders:
   - **m** [kg]: masa del automóvil
   - **c** [N·s/m]: coeficiente de amortiguamiento
   - **k** [N/m]: constante de rigidez (resorte/suspensión)
   - **F₀** [N]: amplitud de fuerza externa
   - **γ** [1/s]: tasa de decaimiento exponencial
   - **x(0), v(0)**: posición y velocidad inicial
   - **T final** [s]: duración de la simulación

3. **Presiona "Simular"** para calcular la solución

4. **Observa:**
   - Panel de animación: auto moviéndose con resorte y amortiguador
   - 4 gráficas en tiempo real: posición, velocidad, diagrama de fase, fuerzas
   - Panel de análisis: clasificación del sistema (subamortiguado/crítico/sobreamortiguado)

---

## Controles de Reproducción

- **▶ Play/Pause:** inicia o pausa la animación
- **⏮ ⏭:** avanza/retrocede por frames
- **Scrubber (slider):** salta a cualquier instante
- **Velocidad:** 0.25× a 4× (esquina inferior derecha)

---

## Panel de Información

Muestra automáticamente:
- Tipo de amortiguamiento (subamortiguado/crítico/sobreamortiguado)
- **ω₀**: frecuencia natural
- **ζ**: factor de amortiguamiento (relación de amortiguamiento)
- **ω_d**: frecuencia amortiguada (si es oscilatorio)
- **T**: período de oscilación
- **Δ = c² − 4mk**: discriminante
- Desplazamiento y velocidad máximos

---

## Ejemplo: Sistema Subamortiguado

**Parámetros por defecto:**
- m = 1200 kg
- c = 80 N·s/m
- k = 200 N/m
- F₀ = 600 N
- γ = 2 s⁻¹
- x(0) = 0 m, v(0) = 4 m/s

**Resultado:** Sistema **subamortiguado** (Δ < 0) → oscilaciones amortiguadas que convergen a x = 0

---

## Requisitos

✅ **Navegador moderno** (Chrome, Firefox, Safari, Edge)  
✅ **Sin instalación** — es un archivo HTML único  
✅ **Sin internet** — funciona offline  
✗ No requiere Node.js, Python, ni dependencias

---

## Archivo

```
simulador_ode_interactivo.html    — Archivo principal (autocontenido)
README.md                          — Este archivo
requirements.txt                   — (Referencia: Python no requerido para usar el HTML)
```

---

## Para presentar en clase

1. Abre el HTML en la clase
2. Muestra el comportamiento con los parámetros por defecto
3. Cambia valores en vivo para ilustrar:
   - Efecto de aumentar `c` (más amortiguamiento → menos oscilaciones)
   - Efecto de aumentar `k` (más rigidez → más frecuencia)
   - Cambios en `F₀` y `γ` (fuerza externa)
4. Haz clic en "Simular" para recalcular instantáneamente

---

**Creado con:** HTML5 Canvas + RK4 Numérico  
**Autor:** Simulación para EDO — Automóvil con Amortiguamiento  
**Materia:** Ecuaciones Diferenciales
