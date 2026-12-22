# Análisis transcriptómico comparativo en sangre periférica: COVID-19 vs infección bacteriana (GSE161731)

**Autor:** Álvaro Hidalgo Castillo  
**Asignatura:** Análisis de Datos Ómicos (PEC 2)  
**Fecha:** Diciembre 2026

## Descripción

Este repositorio contiene el código y el informe de un análisis reproducible de expresión génica diferencial mediante RNA-seq sobre una submuestra de **75 individuos independientes** del conjunto público **GSE161731** (McClain et al., 2021), pertenecientes a las cohortes:
- **Bacterial:** 22 muestras
- **COVID19:** 35 muestras
- **healthy:** 18 muestras

El objetivo es diferenciar la respuesta transcripcional del huésped frente a SARS-CoV-2 y frente a infecciones bacterianas, controlando por variables confusoras (`batch`, `age_cent` y `race`), validando la robustez con una metodología alternativa y caracterizando funcionalmente los genes sobreexpresados en COVID-19.

## Estructura del repositorio

```text
PEC_2/
├── README.md
├── .gitignore
├── PEC_2_Codigo.Rmd                 # Código fuente completo y reproducible
├── PEC_2.pdf                        # Informe final
├── references.bib                   # Bibliografía (si aplica)
└── Figura*.png                      # Figuras exportadas del análisis PCA
