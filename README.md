# 🗣️ Backpropagation — Reconocimiento de Vocales

Red neuronal multicapa entrenada con el algoritmo **Backpropagation** para reconocer las cinco vocales del español. Desarrollada en MATLAB App Designer.

![MATLAB](https://img.shields.io/badge/MATLAB-App_Designer-0076A8?style=flat&logo=mathworks&logoColor=white)
![IA](https://img.shields.io/badge/Red_Neuronal-Backpropagation-6A5ACD?style=flat)
![Reconocimiento](https://img.shields.io/badge/Tarea-Reconocimiento_de_Patrones-E34F26?style=flat)

---

## 📌 Descripción

Aplicación que implementa una red neuronal multicapa entrenada con **Backpropagation** (retropropagación del error) para reconocer las vocales A, E, I, O, U. La red aprende a clasificar patrones de entrada ajustando sus pesos mediante gradiente descendente.

---

## 🧠 ¿Cómo funciona?

1. Se cargan los patrones de entrenamiento desde `entradas.txt`
2. La red neuronal se entrena usando el algoritmo de Backpropagation
3. Los pesos finales entrenados se guardan en `pesos_finales.txt` y `pesos_finales.mat`
4. La red clasifica nuevas entradas y guarda los resultados en `salidas.txt`

---

## 📁 Archivos

| Archivo | Descripción |
|---|---|
| `vocales.mlapp` | Aplicación principal en MATLAB App Designer |
| `entradas.txt` | Patrones de entrada para entrenamiento |
| `pesos_finales.txt` | Pesos de la red después del entrenamiento |
| `pesos_finales.mat` | Pesos en formato MATLAB |
| `salidas.txt` | Resultados de clasificación |

---

## 🔬 Comparación de redes neuronales implementadas

| Red | Capas | Uso |
|---|---|---|
| Perceptrón | 1 capa | Clasificación lineal simple |
| ADALINE | 1 capa | Minimización error cuadrático |
| Backpropagation | Multicapa | Reconocimiento de patrones complejos |

---

## 🛠️ Requisitos

- MATLAB R2020 o superior

---

## 🚀 Cómo correrlo

1. Abre MATLAB
2. Navega hasta la carpeta del proyecto
3. Abre `vocales.mlapp` en App Designer
4. Clic en **Run** ▶️

---

## 👩‍💻 Desarrollada por

**Yisela Forero**  
[github.com/yiselaforero010](https://github.com/yiselaforero010)
