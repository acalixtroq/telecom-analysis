# Análisis de Comportamiento, Segmentación y Retención de Clientes — ConnectaTel

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/acalixtroq/telecom-analysis/blob/main/S7_Version_Estudiante_Project_ConnectaTel.ipynb)

## 🎯 Contexto y Objetivo del Proyecto
**ConnectaTel**, empresa de telecomunicaciones en Latinoamérica, buscaba comprender los patrones de consumo de su base de clientes (registrados hasta 2024) para optimizar su oferta comercial y diseñar estrategias de retención. 

A partir de **4,000 perfiles de usuarios** y **40,000 registros de interacción** (llamadas y mensajes), se realizó un proceso integral de auditoría de calidad de datos, análisis exploratorio (EDA), detección de valores atípicos (*outliers*) y segmentación demográfica y conductual.

---

## 📂 Fuentes de Datos
* **`plans.csv`**: Estructura tarifaria de los planes disponibles (`Básico` a $12/mes y `Premium` a $25/mes), incluyendo límites y costos por excedentes.
* **`users_latam.csv`**: Datos demográficos de 4,000 clientes (edad, ciudad, fecha de registro, plan contratado y fecha de cancelación/*churn*).
* **`usage.csv`**: Historial de 40,000 eventos de consumo (tipo de servicio `call`/`text`, fecha, duración de llamadas y longitud de mensajes).

---

## 🛠️ Metodología y Decisiones Técnicas
1. **Limpieza y Calidad de Datos (`pandas`, `numpy`):**
   * **Tratamiento de valores centinela:** Se identificaron edades inválidas (`-999`) que distorsionaban la media (bajándola a 33.7 años) y se imputaron con la **mediana (47 años)**. Asimismo, se estandarizaron 96 registros con `?` en `city` como valores nulos (`pd.NA`).
   * **Validación temporal:** Se aislaron 40 registros (1%) con fechas futuras imposibles (`2026`) fuera del corte operativo de 2024.
   * **Diagnóstico de nulos (MAR):** Se comprobó estadísticamente que los nulos en `duration` (55.2%) y `length` (44.7%) correspondían a un patrón *Missing At Random* (las llamadas no registran longitud de texto y viceversa), manteniendo los `NaN` para preservar la integridad de las distribuciones.
2. **Ingeniería de Características y Agregación:** Consolidación de métricas de consumo individual (`cant_mensajes`, `cant_llamadas`, `cant_minutos_llamada`) y cruce relacional con los perfiles de usuario.
3. **Detección de Outliers mediante IQR (`seaborn`, `matplotlib`):** Evaluación mediante *boxplots* y cálculo de límites superiores por Rango Intercuartílico. Se tomó la decisión de **conservar los valores atípicos** al confirmar que representan comportamientos reales de consumo intensivo (*power users*) y no errores de sistema.
4. **Segmentación de Clientes:** Clasificación de usuarios por **Nivel de Uso** (`Bajo uso`, `Uso medio`, `Alto uso`) y **Grupo Etario** (`Joven`, `Adulto`, `Adulto Mayor`).

---

## 📊 Hallazgos Clave (Insights)
* **Distribución de Planes:** El **64.9%** de los clientes contrata el plan *Básico*, mientras que el **35.1%** opta por el plan *Premium*.
* **Perfil Demográfico Principal:** El segmento **Adulto (30–59 años)** constituye el núcleo de la cartera con más de **2,000 usuarios**, seguido por **Adulto Mayor (60+)** con más de **1,250 usuarios**. El segmento **Joven (<30 años)** es minoritario (<800 clientes).
* **Comportamiento de Consumo:** Casi **3,000 clientes** se concentran en el segmento de **Uso medio** (entre 5 y 9 interacciones), con distribuciones asimétricas positivas (sesgadas a la derecha).
* **Valor de los *Power Users*:** Se detectaron **109 usuarios atípicos** en duración de llamadas (superando el umbral IQR de 61.86 minutos y alcanzando hasta **155.69 minutos**). Estos consumos extremos se concentran en el **Plan Premium**, justificando económicamente la existencia de la tarifa superior.

---

## 💡 Recomendaciones de Negocio
1. **Retención en el Core del Negocio:** Enfocar las campañas de fidelización en el segmento **Adulto de Uso Medio**, que sostiene el volumen principal de ingresos recurrentes.
2. **Programas VIP para *Power Users*:** Diseñar beneficios exclusivos o paquetes adicionales (*add-ons*) de minutos para los usuarios intensivos del plan *Premium* con el fin de blindar su permanencia.
3. **Captación del Segmento Joven:** Crear planes de entrada con mayor énfasis en mensajería y datos móviles dirigidos a menores de 30 años para corregir la baja penetración en ese grupo.

---

## 🚀 Cómo Revisar y Ejecutar el Proyecto
* **Ejecución directa en la nube:** Haz clic en el botón **Open in Colab** en la parte superior de este documento.
* **Ejecución local:** Clona este repositorio, instala `pandas`, `numpy`, `matplotlib` y `seaborn`, y ejecuta secuencialmente el archivo [`S7_Version_Estudiante_Project_ConnectaTel.ipynb`](./S7_Version_Estudiante_Project_ConnectaTel.ipynb).
