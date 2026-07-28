# Proyecto de Machine Learning: Rendimiento Académico

## Descripción
Este proyecto implementa dos modelos supervisados para apoyar la detección temprana de riesgo académico:

1. **Clasificación:** predecir si un alumno aprobará o reprobará.
2. **Regresión:** estimar la calificación final del alumno.

El dataset contiene 200 registros sintéticos y fue construido con una semilla fija para que los resultados sean reproducibles.

## Estructura
```text
Proyecto_MachineLearning/
├── Dataset/
│   ├── alumnos.csv
│   └── alumnos.xlsx
├── Clasificacion/
│   └── clasificacion.ipynb
├── Regresion/
│   └── regresion.ipynb
├── Imagenes/
│   └── graficas del análisis
├── Documentacion/
│   ├── Reporte_Tecnico.docx
│   └── Reporte_Tecnico.pdf
├── requirements.txt
└── README.md
```

## Herramientas utilizadas
- Python
- Pandas y NumPy
- Scikit-Learn
- Matplotlib
- Jupyter / Google Colab
- Excel
- GitHub

## Variables
- Promedio parcial
- Asistencia
- Horas de estudio
- Accesos a Moodle
- Tareas entregadas
- Participación en clase
- Calificación final
- Resultado: Aprueba o Reprueba

## Ejecución
1. Abrir `clasificacion.ipynb` o `regresion.ipynb` en Jupyter o Google Colab.
2. En Google Colab, cargar `alumnos.csv` en `/content/alumnos.csv`.
3. Ejecutar todas las celdas en orden.
4. Revisar las métricas, gráficas e interpretaciones generadas.

Instalación local:
```bash
pip install -r requirements.txt
jupyter notebook
```

## Resultados obtenidos
### Clasificación
| Modelo | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Árbol de decisión base | 0.775 | 0.800 | 0.667 | 0.727 |
| Random Forest optimizado | 0.925 | 0.941 | 0.889 | 0.914 |

Mejores hiperparámetros: `{'max_depth': 8, 'min_samples_leaf': 2, 'min_samples_split': 2, 'n_estimators': 100}`

### Regresión
| Modelo | MAE | MSE | RMSE | R² |
|---|---:|---:|---:|---:|
| Árbol de decisión base | 3.631 | 19.288 | 4.392 | 0.555 |
| Random Forest optimizado | 2.410 | 8.898 | 2.983 | 0.795 |

Mejores hiperparámetros: `{'max_depth': 8, 'min_samples_leaf': 1, 'min_samples_split': 2, 'n_estimators': 100}`

## Integrantes
- [martin abelardo]
- [luiz lazaro]
- [roberto carlos]

## Nota académica
Los datos son sintéticos y tienen fines educativos. Para un uso institucional real se requerirían datos históricos, autorización, anonimización, revisión de sesgos y validación periódica.
