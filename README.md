# Analítica industrial de punta a punta con datos simulados

**Caso de estudio:** detección de anomalías ligera, vida útil restante, optimización multiobjetivo de la producción, reporte automático de turno y asistente de mantenimiento, sobre una planta de inyección de plástico simulada.

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)]([https://colab.research.google.com/github/cflores23/NOMBRE-DEL-REPO/blob/main/analitica_industrial_simulada.ipynb](https://colab.research.google.com/drive/1qkkPNPwdN3gJO4tIooYRUrrDb_hwj4DC#scrollTo=YzlClFvCNwSn))

> ⚠️ **Todos los datos son simulados.** Este repositorio muestra un método y compara enfoques en condiciones controladas. **No** demuestra el ahorro ni el desempeño que se obtendría en una planta real.

---

## La pregunta del caso

Muchas plantas generan datos de sensores, calidad y producción que nadie convierte en decisiones. Con un presupuesto de IA pequeño (sin plataformas industriales completas), ¿qué se puede construir y qué decisiones de diseño importan de verdad?

El cuaderno recorre el flujo completo y compara alternativas en cada paso:

| Módulo | Qué hace |
|---|---|
| 1. Simulación | 6 inyectoras, 14 días, un dato por minuto, con 3 anomalías sembradas y datos sucios |
| 2. Calidad de datos | Huecos, duplicados, valores imposibles y sensores congelados |
| 3. OEE y Pareto | Cuánto se produce realmente y dónde se pierde el tiempo |
| 4. Detección de anomalías | Carta de control EWMA (ligera) frente a Isolation Forest |
| 5. Vida útil restante (RUL) | Tendencia exponencial con intervalos de incertidumbre por *bootstrap* |
| 6. Optimización (NSGA-II) | Programación de 36 órdenes con 3 objetivos, cambios de molde y una ventana de mantenimiento derivada de la RUL |
| 7. Reporte de turno | Resumen determinista (Markdown y HTML) con KPIs, alarmas y acciones |
| 8. Asistente | Búsqueda sobre una base de conocimiento ilustrativa más contexto en vivo de las alarmas |

## Hallazgos principales (semilla 42)

| Tema | Resultado | Condición |
|---|---|---|
| Detección | EWMA: precisión 0.92, recall 0.91. Isolation Forest: recall 0.28 | Anomalías graduales o puntuales en una sola variable; las que rompen correlaciones **no se simularon** |
| Anticipación | La degradación de M3 se avisó ~116 h antes de la falla | Con límite de control L=6 |
| Falsas alarmas | L=3 → ~58 por máquina y día; L=6 → ~2; L=8 → ~0.8 (recall 0.84) | El límite es una decisión de negocio |
| Ligereza | EWMA ≈ 1 KB y microsegundos por muestra; Isolation Forest ≈ 1.2 MB y varios ms | Medido en Colab/PC, **no** en hardware de borde |
| RUL | Error de -22 h a 96 h de la falla, -2 h a 48 h y ~0 h a 24 h | La incertidumbre baja al acercarse a la falla |
| Optimización | Plan recomendado frente a la heurística de fecha de entrega: -29 % de retraso, -3 % de duración total, -48 % de horas de cambio de molde | Con población inicial sembrada con la heurística; sin sembrar, NSGA-II no la igualó en retraso en una prueba previa |

Las lecciones completas, incluidos los errores y lo que no funcionó, están en la **sección 10 del cuaderno**.

## Vistazo

![Detección EWMA](imagenes/03_deteccion_ewma.png)
![Vida útil restante](imagenes/04_rul_m3.png)
![Frente de Pareto](imagenes/05_pareto_nsga2.png)
![Plan de producción](imagenes/06_gantt_nsga2.png)

## Cómo ejecutarlo

1. Abre el cuaderno en Colab con el botón de arriba (o súbelo a Google Colab).
2. Ejecuta *Entorno de ejecución → Ejecutar todo*. No requiere instalar nada: usa `numpy`, `pandas`, `scipy`, `scikit-learn` y `matplotlib`. Tarda del orden de un minuto.
3. Las tablas, figuras y reportes se guardan en la carpeta `salidas/`.

## Cómo reutilizarlo con datos reales

Todo se parametriza en el diccionario `CFG` y el punto de entrada es `cargar_datos()`:

```python
df, meta = cargar_datos("csv", "datos_planta.csv")
```

El CSV necesita estas columnas: `timestamp`, `maquina`, `estado` (1 marcha / 0 paro), `temp_cilindro`, `presion_inyeccion`, `tiempo_ciclo`, `vibracion_rms`, `corriente`, `piezas`, `defectos`, `causa_paro`. La columna `anomalia_real` es opcional (sin ella no se calculan métricas, pero sí alarmas).

La sección 11 del cuaderno explica qué cambia en cada módulo con datos reales (rangos físicos, calibración con periodos sanos validados, historial de fallas, órdenes y matriz de cambios de molde del ERP/MES, etc.).

## Limitaciones

* Datos simulados y relativamente limpios; una planta real tendrá más ruido, cambios de régimen y etiquetas incompletas.
* Las métricas de detección usan etiquetas sembradas; en la práctica se construyen con el historial de fallas y la validación de mantenimiento.
* La RUL usa una tendencia exponencial: sirve para degradación progresiva, no para fallas súbitas.
* Las falsas alarmas se cuentan por ventana de 5 minutos; en operación se agrupan en episodios.
* La base de conocimiento del asistente es ilustrativa y no sustituye los manuales del fabricante.
* Un sistema que actúe sobre el control de la planta, y no solo la observe, requiere análisis de ciberseguridad OT y de seguridad funcional que este proyecto no cubre.

## Estructura

```
├── analitica_industrial_simulada.ipynb   # el caso de estudio completo
├── imagenes/                             # figuras usadas en este README
└── salidas/                              # se genera al ejecutar el cuaderno
```

## Tecnologías

Python · NumPy · pandas · SciPy · scikit-learn · Matplotlib · NSGA-II implementado desde cero

## Autor

**Camilo Flores-Rodríguez** · Ingeniero en Sistemas Computacionales y Maestro en Computación Aplicada · IA aplicada, optimización y desarrollo de software
[LinkedIn](https://www.linkedin.com/in/camilo-flores-rodriguez) · [GitHub](https://github.com/cflores23)
