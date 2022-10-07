# Desarrollo Dirigido por Modelos

El MDD es un paradigma de desarrollo de software, en el cual se usan los modelos para representar tanto los sistemas como los artefactos de software. Los modelos se especifican primero a un alto nivel de abstracción y de forma independiente de la tecnología, luego mediante transformaciones se puede llegar a modelos concretos y finalmente a la generación de código fuente.

### 1. El ciclo de vida dirigido por modelos
El ciclo de vida dirigido por modelos se basa en las mismas fases de desarrollo de software tradicional, siendo la principal diferencia los productos o artefactos resultantes de cada fase.

EL MDD identifica distintos tipos de modelos:

* CIMs - Computacional Independent Model.- Modelos con alto nive de abstracción independiente del cualquier metodología comutacional
* PIMs - Plataform Independent Model.- Modelos independientes de cualquier tecnología de implementación
* PSM - Platform Specific Model.- Modelos que especifican el sistema en términos de contrucciones de implementación disponibles en alguna tecnología específica
* IMs - Implementation Model.- Modelos que representan el código fuente en sí mismo.
A continuación se muestra los modelos resultantes de cada fase de del desarrollo de software:

![](https://github.com/manuelarmijos/wiki-clase01/blob/main/mdd_ciclo_vida.png)

En el desarrollo de software tradicional las transormaciones entre modelos la mayoría de veces son realizadas con la intervención humana, en cambio las transformaciones en MDD son ejecutadas por herramientas. A continuación se muestra los tres pasos principales en el proceso MDD:


![](https://github.com/manuelarmijos/wiki-clase01/blob/main/mdd_pasos_principales.png)


### 2. Orígenes de MDD<br/>
MDD es la evolución natural de la Ingeniería de Software basada en modelos constituida de las reformulaciones y asociaciones de ideas anteriores, enriquecida mediante el agregado de transformaciones automáticas entre modelos. 
MDD en sus orígenes mantiene una fuerte coincidencia con el concepto de Abstracción y refinamientos sucesivos que se limitan a transformar un modelo formal en otro modelo formal escrito en el mismo lenguaje, mientras que MDD es más amplio pues ofrece la posibilidad de transformar modelos escritos en distintos lenguajes.


### 3. Beneficios de MDD<br/>
MDD permite mejorar las prácticas corrientes de desarrollo de software, cuyas ventajas son las siguientes:
* Incremento en la productividad: MDD reduce los costos en Desarrollo de Software mediante la generación automática del código y otros artefactos a partir de los modelos.
* Adaptación a los cambios tecnológicos: MDD ayuda a solucionar el problema de los componentes de software que se vuelvan obsoletos a través de una arquitectura fácil de mantener donde los cambios se implementan rápida y consistentemente, habilitando una migración eficiente de los componentes hacia las nuevas tecnologías.
* Adaptación a los cambios en los requisitos: Cuando usamos un proceso MDD, agregar o modificar una funcionalidad de negocios es una
tarea bastante sencilla, ya que el trabajo de automatización ya está hecho.
* Consistencia: A través de la automatización MDD favorece la generación consistente de los artefactos.
* Re-uso: en MDD se invierte en el desarrollo de modelos y transformaciones. Esta inversión se va amortizando a medida que los modelos y las transformaciones son re-usados.
* Mejoras en la comunicación con los usuarios: Los modelos omiten detalles de implementación que no son relevantes para entender el comportamiento lógico del sistema.
* Mejoras en la comunicación entre los desarrolladores: Los modelos facilitan el entendimiento del sistema por parte de los distintos desarrolladores.
* Captura de la experiencia: Al capturar su experiencia en los modelos y en las transformaciones, otros miembros del equipo pueden aprovecharla sin requerir su presencia.
* Los modelos son productos de larga duración: Los modelos de alto nivel son resistentes a los cambios a nivel plataforma y sólo sufren cambios cuando lo hacen los requisitos del negocio.
* Posibilidad de demorar las decisiones tecnológicas: Cuando aplicamos MDD, las primeras etapas del desarrollo se focalizan en las actividades de modelado. Esto significa que es posible demorar la elección de una plataforma tecnológica cuando se disponga de información que permita realizar una elección más adecuada.