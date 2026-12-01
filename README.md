<div align="center">

# 🌱 Clasificación Textural de Suelos y Evaluación de Aptitud de Cultivo
### Basada en humedad, temperatura, pH y conductividad eléctrica

**EQUIPO 07 — FUNDAMENTOS DE DISEÑO (2026-2)**  
*Ingeniería Ambiental • Ingeniería Informática • Ingeniería Industrial*  
**Universidad Peruana Cayetano Heredia (UPCH)**

[![ODS 15](https://img.shields.io/badge/ODS_15-Vida_de_Ecosistemas_Terrestres-56C02B?style=for-the-badge)](https://sdgs.un.org/goals/goal15)
[![ODS 2](https://img.shields.io/badge/ODS_2-Hambre_Cero-DDA63A?style=for-the-badge)](https://sdgs.un.org/goals/goal2)
[![ODS 9](https://img.shields.io/badge/ODS_9-Industria,_Innovación_e_Infraestructura-FD6925?style=for-the-badge)](https://sdgs.un.org/goals/goal9)

</div>

---

## 🌐 Descripción del Equipo

Somos el **Equipo 07** del curso **Fundamentos de Diseño 2026-2**, conformado por estudiantes de las carreras de **Ingeniería Ambiental**, **Ingeniería Informática** e **Ingeniería Industrial** de la Universidad Peruana Cayetano Heredia. Nuestro objetivo es aplicar la metodología de diseño en ingeniería para desarrollar soluciones innovadoras con impacto social, tecnológico y ambiental.

---

## 1. Problemática: Limitaciones en la Clasificación Textural y la Evaluación de Aptitud de Suelos Agrícolas en el Perú

<div align="justify">

En el Perú, el suelo de aptitud agropecuaria es el recurso más escaso del país, pues abarca alrededor del **7%** del territorio y, según la clasificación de uso mayor de ONERN (1985), apenas el **3.8%** es apto para cultivos en limpio y el **2.1%** para cultivos permanentes (9). A esta escasez se suma su deterioro acelerado:

</div>

| Región / Alcance | Situación Crítica del Suelo Agrícola |
| :--- | :--- |
| **Costa Peruana** | Al menos el **40%** presenta salinización y mal drenaje (ej. cuenca baja del río Jequetepeque) (6, 9). |
| **Sierra Peruana** | Más del **60%** sufre erosión de mediana a extrema gravedad (9). |
| **Amazonía Peruana** | Unas **5 millones de hectáreas** han sido abandonadas por pérdida de fertilidad y erosión (9). |
| **Nivel Nacional** | Alrededor de **8 millones de hectáreas** se encuentran severamente erosionadas (9). |

<div align="justify">

Si bien el MIDAGRI advierte que esta clasificación es antigua (9), las cifras permiten dimensionar la magnitud del problema. Dado este panorama, elegir bien qué cultivar en cada parcela es una decisión crítica, ya que depende de conocer la **textura, el pH y la conductividad eléctrica (CE)** del suelo (4, 5).

Sin embargo, en un país con más de **2.2 millones de unidades agropecuarias** (8), la caracterización convencional requiere muestreo de campo y análisis de laboratorio —procesos lentos y laboriosos (2, 3)— cuyos resultados confiables exigen procedimientos de calidad y personal capacitado (1). En consecuencia, su uso rutinario en parcelas pequeñas es limitado y el productor termina decidiendo qué sembrar sin información inmediata sobre su suelo.

### 📌 Delimitación del Problema

- **Población objetivo:** Parcelas agrícolas de pequeños y medianos productores del Perú.
- **Dentro del alcance:** Estimación en campo de la textura del suelo a partir de humedad, temperatura, pH y CE para emitir un diagnóstico preliminar de aptitud hacia un cultivo objetivo.
- **Fuera de alcance:** Medición directa de nutrientes (nitrógeno, carbono, sulfatos) y sustitución de análisis químicos completos de laboratorio.

> **Síntesis:** Existe una falta de herramientas accesibles y rápidas en campo que permitan clasificar la textura del suelo y relacionarla con el pH y la CE para determinar su aptitud frente a un cultivo específico.

</div>

---

## 2. Fundamentos de la Problemática dentro de los Objetivos de Desarrollo Sostenible (ODS)

<div align="justify">

El prototipo aborda la degradación de tierras, la selección adecuada de cultivos y la adopción de soluciones tecnológicas accesibles como ejes centrales, alineándose con la **Agenda 2030** mediante metas e indicadores específicos ajustados al alcance de validación técnica del proyecto:

</div>

### 🎯 ODS Principal

- **ODS 15: Vida de Ecosistemas Terrestres**
  - **Meta 15.3:** Luchar contra la desertificación, rehabilitar las tierras y los suelos degradados, incluidas las tierras afectadas por la desertificación, la sequía y las inundaciones, y procurar lograr un mundo con efecto neutro en la degradación de las tierras.
  - **Indicador 15.3.1:** Proporción de tierras degradadas sobre la superficie total (monitoreada en el proyecto mediante el registro *in situ* de salinidad por Conductividad Eléctrica, acidez por pH, humedad y clase textural en parcelas de prueba).
  - **Fundamentación:** Dado que más de 8 millones de hectáreas sufren erosión severa y el 40% de los valles costeros peruanos se ven afectados por salinización (9), el aporte central del prototipo es servir como un instrumento accesible para evaluar el estado físico y químico del suelo en campo, proporcionando bases técnicas para prevenir la pérdida de fertilidad y la degradación de los agroecosistemas (4, 6, 7).

### 🔗 ODS Secundarios

- **ODS 2: Hambre Cero**
  - **Meta 2.4:** Asegurar la sostenibilidad de los sistemas de producción de alimentos y aplicar prácticas agrícolas resilientes que aumenten la productividad y la producción, contribuyan al mantenimiento de los ecosistemas y mejoren progresivamente la calidad de la tierra y del suelo.
  - **Indicador 2.4.1:** Proporción de la superficie agrícola en que se practica una agricultura productiva y sostenible (respaldada mediante la evaluación previa de aptitud del suelo según su clase textural, pH, temperatura y CE).
  - **Fundamentación:** Al conocer la clasificación textural del suelo y sus parámetros de pH y salinidad (4, 5), el pequeño y mediano productor puede seleccionar el cultivo más compatible con las condiciones reales de su parcela, evitando pérdidas por incompatibilidad agronómica y aprovechando de manera sostenible las tierras agrícolas escasas (1, 4, 9).

- **ODS 9: Industria, Innovación e Infraestructura**
  - **Meta 9.5:** Aumentar la investigación científica y mejorar la capacidad tecnológica de los sectores industriales de todos los países, en particular los países en desarrollo, fomentando la innovación.
  - **Indicador 9.5.1:** Gastos en investigación y desarrollo en proporción al PIB y número de investigadores (enmarcado aquí en el desarrollo y validación de un prototipo de sistema embebido aplicado al diagnóstico agrícola).
  - **Fundamentación:** Frente a las limitaciones de los análisis de laboratorio tradicionales —lentos, costosos y dependientes de personal especializado (1, 2, 3)—, el proyecto propone una solución tecnológica basada en sensores y clasificación de textura que acerca el diagnóstico técnico a contextos con recursos limitados (4, 8).

---

## 3. Enfoque del Proyecto y Propuesta de Valor

<div align="justify">

El proyecto consiste en un **sistema embebido portátil** para la clasificación textural de suelos y evaluación de aptitud de cultivo sin recurrir a análisis de laboratorio tradicionales o costosos (2, 3).

1. **Adquisición de datos en tiempo real:** El dispositivo mide simultáneamente **humedad, temperatura, pH y conductividad eléctrica (CE)** de la muestra de suelo.
2. **Clasificación textural por software:** A partir de las lecturas obtenidas, el sistema infiere el comportamiento de retención hídrica del suelo y la clasifica dentro de las **12 categorías del Triángulo Textural de Suelos del USDA** (ej. *franco, arcillo-arenoso o arcillo-limoso*) (2, 3, 8).
3. **Diagnóstico de aptitud:** Finalmente, cruza la textura estimada con los valores de pH, CE y los requerimientos agronómicos del cultivo objetivo elegido por el usuario, emitiendo una recomendación preliminar de aptitud agrícola (4).

</div>

---

## 4. Beneficios Clave

| Pilar de Impacto | Descripción del Beneficio |
| :--- | :--- |
| 💰 **Ahorro y Eficiencia** | Reduce costos frente a análisis tradicionales de laboratorio y evita pérdidas económicas derivadas de establecer cultivos incompatibles con el suelo (1, 7). |
| ⚡ **Decisiones In Situ** | Proporciona orientación inmediata sobre qué cultivos sembrar según la textura, pH y CE de la parcela (4, 5). |
| 🌍 **Conservación del Suelo** | Facilita la identificación temprana de suelos salinos o con baja aptitud agrícola, apoyando la prevención de la degradación de tierras (6, 7, 9). |
| 🤝 **Democratización Tecnológica** | Acerca herramientas de diagnóstico agrícola a pequeños y medianos productores rurales con recursos limitados (1, 4). |

---

## 📚 Referencias Bibliográficas

1. *(Agregar referencia 1)*
2. *(Agregar referencia 2)*
3. *(Agregar referencia 3)*
4. *(Agregar referencia 4)*
5. *(Agregar referencia 5)*
6. *(Agregar referencia 6)*
7. *(Agregar referencia 7)*
8. *(Agregar referencia 8)*
9. *(Agregar referencia 9)*
