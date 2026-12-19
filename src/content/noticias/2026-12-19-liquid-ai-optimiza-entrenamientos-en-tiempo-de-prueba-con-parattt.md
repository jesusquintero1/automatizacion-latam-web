---
titulo: "Liquid AI optimiza entrenamientos en tiempo de prueba con ParaTTT"
resumen: "Liquid AI presentó ParaTTT, una arquitectura que paraleliza capas de entrenamiento durante inferencia mediante memorias MLP profundas. Su modelo de 340M parámetros logra velocidades 7.3× superiores a TTT-MLP y supera a Gated DeltaNet y Mamba-2 en tareas de extracción de documentos."
porQueImporta: "Las optimizaciones en velocidad de inferencia y precisión en extracción de documentos impactan directamente en soluciones de OCR y procesamiento automático de formularios, críticos para empresas de servicios compartidos y centros de operaciones en Latinoamérica que manejan volúmenes masivos de papeleo administrativo."
categoria: "Inteligencia Artificial"
imagen: "https://live.staticflickr.com/6188/6125657345_af7cc229f2_b.jpg"
imagen_atribucion: "Foto: CodonAUG · Openverse · CC BY 2.0"
imagen_fuente: "Openverse"
fuente:
  nombre: "MarkTechPost"
  url: "https://www.marktechpost.com/2026/12/19/liquid-ai-parattt-parallel-test-time-training/"
fecha: 2026-12-19T09:26:59Z
tags:
  - "test-time-training"
  - "extracción-documentos"
  - "velocidad-inferencia"
  - "liquid-ai"
  - "mpl-memoria"
---

## Contexto: Entrenamientos adaptativos en tiempo real

El entrenamiento en tiempo de prueba (TTT, test-time training) representa una frontera importante en modelos de lenguaje modernos. A diferencia del enfoque tradicional donde un modelo se congela tras el preentrenamiento, TTT permite que la red se adapte ligeramente durante la inferencia, mejorando su desempeño en tareas específicas sin requerir reentrenamiento completo. Esto es particularmente valioso en escenarios industriales donde un modelo debe adaptarse a nuevos tipos de documentos, formatos de entrada variables o contextos específicos de un cliente sin invertir semanas en reentrenamiento.

Liquid AI, fundada por ex investigadores del MIT especializado en arquitecturas de redes neuronales eficientes, ha estado explorando cómo hacer que estos entrenamientos adaptativos sean escalables y rápidos. El desafío central es que agregar capacidad de aprendizaje durante inferencia típicamente incrementa la carga computacional significativamente, lo que entra en conflicto con los requisitos de latencia en aplicaciones industriales reales.

## ParaTTT: paralelización de capas de memoria

ParaTTT (Parallel Test-Time Training) introduce un cambio arquitectónico fundamental: en lugar de procesar secuencialmente cada capa de entrenamiento durante inferencia, ParaTTT estructura las capas de memoria MLP (multilayer perceptron) de forma que puedan procesarse en paralelo. Esto aprovecha la infraestructura de GPU modernas que están optimizadas para operaciones paralelas masivas.

El modelo de 340 millones de parámetros logra entrenamientos 7.3 veces más rápidos que TTT-MLP, el enfoque anterior de Liquid AI. En términos absolutos, esto significa que lo que antes tomaba decenas de milisegundos por token ahora ocurre en tiempos sustancialmente menores, abriendo viabilidad para sistemas de tiempo real. Adicionalmente, ParaTTT demostró mejor capacidad de recuperación de información (recall) en dos benchmarks estándar: SWDE (Structured Web Data Extraction) y FDA (conjunto de documentos regulatorios de la FDA de EE.UU.), donde superó competidores recientes como Gated DeltaNet y Mamba-2.

## Mejoras técnicas en extracción de documentos

La extracción de información estructurada desde documentos es uno de los casos de uso donde TTT muestra ventajas claras. Un modelo preentrenado genérico tiende a cometer errores sistémicos al enfrentar formatos nuevos o variaciones en la disposición de campos. TTT permite que el modelo "aprenda" durante los primeros documentos de un lote, ajustando internamente sus representaciones para mejor capturar el patrón específico.

ParaTTT acelera este proceso de aprendizaje sin sacrificar precisión. En el benchmark FDA (que contiene documentos reglamentarios complejos), ParaTTT mostró mejoras medibles en recall, es decir, en la capacidad de no perder información relevante. Esto es crítico porque en contextos legales o regulatorios, una omisión de datos puede tener consecuencias graves. La comparación frente a Mamba-2, una arquitectura competitiva reciente, sugiere que el enfoque de paralelización no solo es más rápido sino también más preciso en estos escenarios.

## Lectura para la industria latinoamericana

En Latinoamérica, el procesamiento automático de documentos enfrenta desafíos específicos. Empresas de servicios compartidos en México, Panamá y el Cono Sur procesan regularmente millones de facturas, contratos, reportes regulatorios y comprobantes de pago. Las soluciones actuales, basadas en OCR tradicional o modelos de visión de propósito general, presentan altas tasas de error cuando los documentos están dañados, escaneados de baja calidad o contienen fuentes manuscritas.

La velocidad 7.3× que reporta ParaTTT es particularmente relevante para centros de operaciones que manejan picos de volumen. Si un sistema de extracción debe procesar 10,000 facturas en 2 horas (como es común en facturación masiva), reducir el tiempo de inferencia de 50ms a 7ms por documento libera recursos computacionales para otras tareas o permite procesar en máquinas más modestas. Para un centro en Bogotá, Lima o Buenos Aires, esto se traduce en menores costos de infraestructura en nube y mayor margen operativo.

Aunque Liquid AI es un proveedor de investigación más que de soluciones comerciales lisas, sus hallazgos suelen adoptar distribuidores de IA empresarial (como SambaNova, que ha colaborado con ellos) y plataformas de automatización inteligente de documentos (Intelligent Document Processing, IDP). Los ingenieros que evalúen soluciones de IDP para RPA o automatización en 2027 deberían preguntar explícitamente si sus proveedores han adoptado técnicas de paralelización en tiempo de inferencia; esto será un diferenciador de rendimiento real.

La norma en Latinoamérica sigue siendo sistemas de OCR + reglas heurísticas, o modelos generativos grandes (tipo GPT) consumiendo tokens de forma ineficiente. ParaTTT sugiere una tercera vía: modelos más pequeños, especializados y adaptativos que combinan velocidad con precisión. Para industriales minería, donde se digitalizan manifiestos, recibos de mineral y reportes de seguridad; en alimentos, donde se automatizan inspecciones de lotes y etiquetado; o en oil & gas, donde se procesan reportes operativos masivos, esta es una dirección estratégica.

## Vigilancia a futuro

La próxima fase será ver si ParaTTT logra adoptarse en modelos de mayor escala (500M-1B parámetros) manteniendo los mismos beneficios de velocidad. También hay que monitorear si la arquitectura funciona igualmente bien en contextos de secuencias muy largas (procesamiento de expedientes jurídicos completos de 50+ páginas), donde Mamba-2 ha mostrado ventajas teóricas. Los ingenieros de plantas deben vigilar anuncios de Liquid AI y sus colaboradores comerciales respecto a benchmarks en contextos reales de RPA, no solo datasets académicos.
