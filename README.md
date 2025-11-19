# 🧬 Segmentación 3D de Imágenes Biomédicas mediante StarDist-3D y Redes Neuronales Convolucionales

Este repositorio contiene la implementación completa de un pipeline de **segmentación de núcleos celulares en imágenes 3D de microscopía** utilizando **StarDist-3D**, un método basado en redes neuronales convolucionales que modela cada instancia como un **poliedro estrella-convexo** mediante la predicción de distancias radiales en múltiples direcciones.

El proyecto incluye: preprocesamiento, entrenamiento, predicción, evaluación, generación de máscaras manuales y experimentación con múltiples configuraciones del modelo.

---

## 📁 Estructura del Repositorio

```
📦 StarDist-3D-Segmentation/
│
├── README.md
├── Articulos/                 
│
├── 1_data/
│   └── 1_data.ipynb           
│
├── 2_training/
│   └── 2_training.ipynb       
│
├── 3_prediccion/
│   └── 3_prediccion.ipynb     
│
├── data/                      
├── Ground Truths/             
├── models/                    
└── resultados/                
```

---

# 🧠 Contexto Técnico

La segmentación de instancias en 3D es especialmente compleja debido a:

- La alta densidad de núcleos celulares.  
- El ruido intrínseco de la microscopía 3D.  
- La variabilidad morfológica entre datasets.  
- La dificultad para separar instancias adyacentes.  

Los métodos tradicionales de segmentación semántica no son suficientes para separar núcleos individuales. **StarDist-3D** soluciona este problema representando cada núcleo como un **poliedro estrella-convexo** descrito mediante distancias radiales.

---

# 📚 Fundamentos Teóricos

## 1. Poliedros estrella-convexos

Un objeto 3D es estrella-convexo si existe un punto interno desde el cual cualquier rayo hacia el borde del objeto permanece completamente dentro de él.

StarDist-3D:

- Genera direcciones mediante una malla esférica de Fibonacci  
- Predice las distancias hacia la superficie del núcleo  
- Reconstruye cada instancia mediante triangulación  

---

## 2. Arquitectura del Modelo (U-Net 3D)

StarDist-3D se basa en una **U-Net 3D**, compuesta por:

- Encoder con convoluciones 3D  
- Decoder con upsampling y skip-connections  
- Dos cabezas de salida: probabilidad de foreground y distancias radiales  

### Función de pérdida

Incluye entropía cruzada, MAE ponderado para distancias y regularización.

---

## 3. Non-Maximum Suppression (NMS)

StarDist genera múltiples candidatos para un mismo núcleo.  
NMS los filtra usando:

- Orden por probabilidad  
- Estimación de IoU  
- Supresión de instancias redundantes  

---

# 🛠️ Implementación

## Preprocesamiento — `1_data.ipynb`

Incluye:

- Carga de volúmenes 3D  
- Normalización voxel-wise  
- Corrección de anisotropía  
- Máscaras manuales adicionales con Paintera  
- División train/val  

---

## Entrenamiento — `2_training.ipynb`

Experimentos realizados:

| Modelo | Rayos | Epochs | Steps/Epoch | Datos CABD | Descripción |
|--------|-------|--------|-------------|-------------|-------------|
| 1 | 64 | 40 | 10 | No | Bajo rendimiento |
| 2 | 64 | 100 | 10 | No | Buen rendimiento |
| 3 | 96 | 40 | 10 | No | Mala convergencia |
| 4 | 96 | 40 | 40 | No | Segmentación estable |
| 5 | 128 | 40 | 10 | Sí | Mejor en CABD |

---

## Predicción y Evaluación — `3_prediccion.ipynb`

Genera:

- Máscaras de instancias  
- Mallas poliedrales  
- Métricas: precisión, recall, F1, PQ, IoU  

---

# 📊 Resultados

- Más rayos → mejor precisión geométrica  
- Más epochs → menos ruido  
- Máscaras manuales → mejora en imágenes CABD, peor en dataset base  

---

# 🧩 Limitaciones

- Dependencia de la anisotropía  
- Generación manual de máscaras lenta  
- Dataset reducido  
- Configuración compleja de TensorFlow/CUDA  

---

# 🚀 Líneas Futuras

- Dataset ampliado  
- Auto-optimización de hiperparámetros  
- Nuevas arquitecturas 3D  
- Pipeline completamente automatizado  

---

# ▶️ Reproducibilidad

## Entorno
```bash
conda create -n stardist3d python=3.9
conda activate stardist3d
pip install stardist csbdeep tensorflow numpy tifffile matplotlib glob2 tqdm
```

## Ejecución
```
1_data/1_data.ipynb
2_training/2_training.ipynb
3_prediccion/3_prediccion.ipynb
```

---

# 👥 Autores
- Álvaro Suárez Carbonell  
- Elena Avilés Gil  
- Isabel María Trapero Romero  

---

# 📚 Referencias
Los artículos utilizados se encuentran en `/Articulos/`.
