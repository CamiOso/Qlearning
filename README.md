# Q-Learning: Talleres Prácticos de Control Físico y Robótica

Dos notebooks educativos que enseñan Q-learning aplicado a problemas de control de sistemas físicos reales.

## 📚 Talleres

### 1. **Qlearning_CartPole_Control.ipynb**
Clásico problema de control: mantener un péndulo invertido en equilibrio sobre un carro.

**Conceptos clave:**
- Discretización de espacios continuos (4D → 1296 estados)
- Control en tiempo real
- Estabilidad de sistemas dinámicos
- Parámetros de Q-learning (α, γ, ε)

**Resultados esperados:**
- Primera fase: ~20-50 pasos promedio
- Fase final: ~300-500 pasos promedio
- Mejora: 7-10x mejor que acciones aleatorias

### 2. **Qlearning_RobotLevantarse.ipynb**
Robot humanoidea que aprende a levantarse del suelo (Humanoid Standing).

**Conceptos clave:**
- Discretización de espacios de alta dimensionalidad (17D)
- Recompensas basadas en variables físicas (altura)
- Control de múltiples articulaciones
- Exploración vs explotación en espacios complejos

**Resultados esperados:**
- Primera fase: ~10-30% éxito
- Fase final: ~70-90% éxito
- Altura final: >1.0m (levantado)

## 🚀 Cómo Ejecutar

Ver `COMO_EJECUTAR.md` para instrucciones detalladas.

**Requisitos mínimos:**
```bash
pip install gymnasium[classic-control] gymnasium[mujoco] numpy pandas matplotlib scipy pillow jupyter
```

**Inicio rápido:**
```bash
# Opción 1: Jupyter
jupyter notebook Qlearning_CartPole_Control.ipynb

# Opción 2: VS Code
# Abre el archivo .ipynb y ejecuta celda a celda
```

## 📊 Qué Aprenderás

✓ Discretización de espacios continuos  
✓ Implementación de Q-learning tabular  
✓ Visualización de convergencia  
✓ Control de sistemas físicos con RL  
✓ Análisis de políticas aprendidas  
✓ Comparación: Aprendido vs Aleatorio  

## 📝 Documentación

- `README_Nuevos_Talleres.md` - Detalles comparativos y estructura educativa
- `COMO_EJECUTAR.md` - Guía de ejecución con troubleshooting

## 🎓 Referencia

Basado en conceptos de Qlearning.pdf y siguiendo la estructura de:
- Watkins & Dayan (1992) - Q-learning original
- OpenAI Gymnasium environments
- Clásicos del control: CartPole (Barto et al., 1983) y Humanoid (MuJoCo)

---

Talleres para Sistemas Inteligentes - 2026
