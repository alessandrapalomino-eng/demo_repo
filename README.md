<div align="center">

# 🌱 Clasificación Textural de Suelos y Evaluación de Aptitud de Cultivo
### Basada en humedad, temperatura, pH y conductividad eléctrica

**EQUIPO 07 — FUNDAMENTOS DE DISEÑO (2026-2)**  
*Ingeniería Ambiental • Ingeniería Informática • Ingeniería Industrial*  
**Universidad Peruana Cayetano Heredia (UPCH)**

[![ODS 15](https://img.shields.io/badge/ODS_15-Vida_de_Ecosistemas_Terrestres-56C02B?style=for-the-badge)](https://sdgs.un.org/goals/goal15)
[![ODS 12](https://img.shields.io/badge/ODS_12-Producción_y_Consumo_Responsables-BF8B2E?style=for-the-badge)](https://sdgs.un.org/goals/goal12)
[![ODS 2](https://img.shields.io/badge/ODS_2-Hambre_Cero-DDA63A?style=for-the-badge)](https://sdgs.un.org/goals/goal2)

</div>

---

## 🌐 Descripción del Equipo

Somos el **Equipo 07** del curso **Fundamentos de Diseño 2026-2**, conformado por estudiantes de las carreras de **Ingeniería Ambiental**, **Ingeniería Informática** e **Ingeniería Industrial** de la Universidad Peruana Cayetano Heredia. Nuestro objetivo es aplicar la metodología de diseño en ingeniería para desarrollar soluciones innovadoras con impacto social, tecnológico y ambiental.

---

## 1. Problemática: Limitaciones en la Clasificación Textural y la Evaluación de Aptitud de Suelos Agrícolas en el Perú

<div align="justify">

En el Perú, el suelo de aptitud agropecuaria es el recurso más escaso del país, pues abarca alrededor del **7%** del territorio y, según la clasificación de uso mayor de ONERN (1985), apenas el **3.8%** es apto para cultivos en limpio y el **2.1%** para cultivos permanentes (9). A esta escasez se suma su deterioro acelerado:

</div>

| Región / Alcance | Situación Crítica del Suelo Agrícola | Referencia |
| :--- | :--- | :---: |
| **Costa Peruana** | Al menos el **40%** presenta salinización y mal drenaje (ej. cuenca baja del río Jequetepeque). | (6, 9) |
| **Sierra Peruana** | Más del **60%** sufre erosión de mediana a extrema gravedad. | (9) |
| **Amazonía Peruana** | Unas **5 millones de hectáreas** han sido abandonadas por pérdida de fertilidad y erosión. | (9) |
| **Nivel Nacional** | Alrededor de **8 millones de hectáreas** se encuentran severamente erosionadas. | (9) |

<div align="justify">

Si bien el MIDAGRI advierte que esta clasificación es antigua (9), las cifras permiten dimensionar la magnitud del problema. Dado este panorama, elegir bien qué cultivar en cada parcela es una decisión crítica, ya que depende de conocer la **textura, el pH y la conductividad eléctrica (CE)** del suelo (4, 5).

Sin embargo, en un país con más de **2.2 millones de unidades agropecuarias** (8), la caracterización convencional requiere muestreo de campo y análisis de laboratorio —procesos lentos y laboriosos (2, 3)— cuyos resultados confiables exigen procedimientos de calidad y personal capacitado (1). En consecuencia, su uso rutinario en parcelas pequeñas es limitado y el productor termina decidiendo qué sembrar sin información inmediata sobre su suelo.

### 📌 Delimitación del Problema

* **Población objetivo:** Parcelas agrícolas de pequeños y medianos productores del Perú.
* **Dentro del alcance:** Estimación en campo de la textura del suelo a partir de humedad, temperatura, pH y CE para emitir un diagnóstico preliminar de aptitud hacia un cultivo objetivo.
* **Fuera del alcance:** Medición directa de nutrientes (nitrógeno, carbono, sulfatos) y sustitución de análisis químicos completos de laboratorio.

> **Síntesis:** Existe una falta de herramientas accesibles y rápidas en campo que permitan clasificar la textura del suelo y relacionarla con el pH y la CE para determinar su aptitud frente a un cultivo específico.

</div>

---

## 2. Fundamentos dentro de los Objetivos de Desarrollo Sostenible (ODS)

<div align="justify">

El prototipo aborda la degradación de tierras como eje central, alineándose con la **Agenda 2030** mediante metas e indicadores específicos ajustados al alcance de validación técnica del proyecto:

</div>

### 🎯 ODS Principal

* **ODS 15: Vida de Ecosistemas Terrestres**
  * **Meta 15.3:** Proporcionar una herramienta de monitoreo temprano *in situ* para la detección de indicadores de salinización, erosión y degradación física del suelo.
  * **Indicador 15.3.1:** Registro y seguimiento continuo de parámetros de salinidad (Conductividad Eléctrica) y acidez (pH) en parcelas de prueba.
  * **Fundamentación:** Dado que más de 8 millones de hectáreas sufren erosión severa y el 40% de los valles costeros peruanos se ven afectados por salinización (9), el aporte central del prototipo es servir como un instrumento accesible para el monitoreo frecuente de la salud del suelo, proporcionando bases técnicas para prevenir la pérdida de fertilidad y la degradación de los agroecosistemas (4, 6, 7).

### 🔗 ODS Secundarios

* **ODS 12: Producción y Consumo Responsables**
  * **Meta 12.4:** Promover el uso racional de insumos agrícolas y agua mediante el conocimiento de la retención hídrica y química del suelo.
  * **Indicador 12.4.2:** Reducción en la sobreaplicación de fertilizantes sintéticos a través del diagnóstico previo de la muestra.
  * **Fundamentación:** Como soporte a la conservación del suelo, el prototipo permite orientar la fertilización y el riego según las necesidades reales del cultivo y la textura estimada (1, 7), previniendo la contaminación de acuíferos subterráneos por lixiviación de nitratos y optimizando el recurso hídrico (1, 5).

* **ODS 2: Hambre Cero**
  * **Meta 2.3:** Contribuir al fortalecimiento de la productividad de pequeños productores agrícolas mediante herramientas de diagnóstico de bajo costo.
  * **Indicador 2.3.1:** Optimización del rendimiento agrícola por unidad de superficie cultivada.
  * **Fundamentación:** Al conocer el estado del suelo y su clasificación textural (4), el agricultor toma decisiones informadas para seleccionar el cultivo más apto en parcelas reducidas, mejorando la productividad de tierras agrícolas escasas (1, 4, 9).

---

## 3. Enfoque del Proyecto y Propuesta de Valor

<div align="justify">

El proyecto consiste en un **sistema embebido portátil** para la clasificación textural de suelos y evaluación de aptitud de cultivo sin recurrir a análisis de laboratorio tradicionales o costosos (2, 3).

1. **Adquisición de datos en tiempo real:** El dispositivo mide simultáneamente **humedad, temperatura, pH y conductividad eléctrica (CE)** de la muestra de suelo.
2. **Clasificación textural por software:** A partir de las lecturas obtenidas, el sistema infiere el comportamiento de retención hídrica del suelo y lo clasifica dentro de las **12 categorías del Triángulo Textural de Suelos del USDA** (ej. *franco, arcillo-arenoso o arcillo-limoso*) (2, 3, 8).
3. **Diagnóstico de aptitud:** Finalmente, cruza la textura estimada con los valores de pH, CE y los requerimientos agronómicos del cultivo objetivo elegido por el usuario, emitiendo una recomendación preliminar de aptitud agrícola (4).

</div>

---

## 4. Beneficios Clave

| Pilar de Impacto | Descripción del Beneficio | Referencia |
| :--- | :--- | :---: |
| 💰 **Ahorro y Eficiencia** | Reduce costos frente a análisis tradicionales de laboratorio y evita gastos innecesarios en fertilizantes al ajustar las dosis según el diagnóstico real del suelo. | (1, 7) |
| ⚡ **Decisiones In Situ** | Proporciona orientación inmediata sobre qué cultivos sembrar según el tipo de suelo, previniendo pérdidas de cosecha por incompatibilidad. | (4, 5) |
| 🌍 **Protección Suelo–Agua** | Optimiza la programación del riego según la capacidad de retención hídrica y facilita el monitoreo temprano de salinización para frenar la degradación. | (6, 7, 9) |
| 🤝 **Democratización Tecnológica** | Acerca herramientas de agricultura de precisión a pequeños y medianos productores rurales con recursos limitados. | (1, 4) |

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
