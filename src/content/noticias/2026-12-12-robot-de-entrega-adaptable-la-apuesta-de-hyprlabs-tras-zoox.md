---
titulo: "Robot de entrega adaptable: la apuesta de Hyprlabs tras Zoox"
resumen: "Hyprlabs, fundada por Tim Kentley-Klay (excocreador de Zoox), desarrolla un robot de reparto con capacidad de transformación física. La propuesta busca eliminar comisiones de entrega al cliente final."
porQueImporta: "Los robots de última milla son tecnología clave en logística urbana e industrial. Para LatAm, donde la entrega en ciudades densas es costosa y requiere flotas grandes, una plataforma modular que adapte carga y forma podría reducir flota y costos operativos en distribuidoras locales."
categoria: "Robótica"
imagen: "https://live.staticflickr.com/8224/8312064349_0c7d64ee3e_b.jpg"
imagen_atribucion: "Foto: tomblanton1957 · Openverse · CC BY 2.0"
imagen_fuente: "Openverse"
fuente:
  nombre: "TechCrunch AI"
  url: "https://techcrunch.com/2026/12/11/zoox-co-founders-newest-project-is-a-shape-shifting-delivery-robot/"
fecha: 2026-12-12T00:11:21Z
tags:
  - "robot-entrega"
  - "logistica-autonoma"
  - "shape-shifting"
  - "ultima-milla"
  - "amr"
---

## Contexto: la automatización en la logística de última milla

La entrega de paquetes en zonas urbanas sigue siendo uno de los cuellos de botella más caros de la cadena de suministro global. Las flotas tradicionales de vehículos —furgonetas, motos, bicicletas— requieren personal, combustible y mantenimiento constante. Desde hace una década, empresas como Amazon y startups en Silicon Valley han invertido en robots móviles autónomos (AMR) para automatizar este tramo. Zoox, antes de su adquisición por Amazon en 2020, fue pionera en vehículos autónomos de propósito general; Tim Kentley-Klay fue cofundador y ejecutivo clave en esa transición.

## El proyecto Hyprlabs y la estrategia de forma adaptable

Hyprlabs, la nueva empresa de Kentley-Klay, presenta un robot de entrega con arquitectura modular: su estructura física puede cambiar de forma según el tipo y volumen de carga. Esto contrasta con diseños rígidos actuales (como los de Boston Dynamics o Waymo, que son más especializados). El diferencial comercial declarado es un modelo de negocio sin comisiones para el cliente final —es decir, el usuario paga un precio flat por entrega, no un margen porcentual.

La tecnología de transformación (shape-shifting) implica segmentos articulados, posiblemente con actuadores hidráulicos o eléctricos, que permiten al robot expandir su volumen de carga, cambiar su altura de centro de gravedad, o reconfigurarse para navegar espacios estrechos. Esto es distinto de robots con brazos manipuladores fijos (como algunos prototipos de Digit o Spot de Boston Dynamics).

## Detalles técnicos y funcionalidad operativa

Un robot de entrega con capacidad modular debe resolver varios retos de ingeniería:

**Locomoción adaptativa**: el cambio de forma afecta al equilibrio y tracción. Un sistema de suspensión activa o ruedas omnidireccionales es probable. **Control de carga**: redistribución dinámica de peso según configuración. **Autonomía y navegación**: SLAM (simultaneous localization and mapping) para funcionar en aceras, parques, zonas peatonales; integración con cartografía urbana de alta precisión. **Seguridad**: interacción con peatones, cumplimiento de normativas locales de robots en espacios públicos.

Desde el punto de vista de software, esto requiere middleware de visión 3D, orquestación de actuadores en tiempo real (posiblemente mediante controladores PLC o sistemas embebidos Linux, similar a lo que usa Clearpath Robotics en sus plataformas). La geometría variable plantea también desafíos en almacenamiento de datos de trayectorias y optimización de rutas (problema de bin packing dinámico en 3D).

## Modelo de negocio y sostenibilidad económica

La propuesta de "cero comisiones" es arriesgada pero tiene antecedentes. En teoría, si un robot entrega 50-100 paquetes por turno (vs. 150-200 de un mensajero humano, pero sin pagas ni beneficios), el margen viene de volumen y densidad de operación. La rentabilidad dependerá de:

- Costo capital del robot (fabricación en masa)
- Densidad de demanda en la zona (urban routing efficiency)
- Tiempo de recarga/mantenimiento entre turnos
- Regulaciones municipales (permisos, seguros, responsabilidad civil)

## Lectura para la industria latinoamericana

En América Latina, la entrega de última milla es fragmentada y cara. Ciudades como São Paulo, México DF, Bogotá y Lima tienen densidades urbanas altas pero infraestructura vial irregular, congestión crónica y fragmentación de operadores logísticos. Las grandes distribuidoras (DHL, FedEx, Mercado Libre Logística) enfrentan costos de personal del 40-50% del operativo en zonas urbanas.

Un robot modular es atractivo para escenarios concretos: **entregas de última milla en centros comerciales cerrados** (donde la regulación es menor), **distribución en campus industriales o de oficinas** (escala menor pero controlada), **pick-and-pack en almacenes urbanos** con integración a sistemas MES existentes. No es viable aún para entregas puerta-a-puerta masivas en barrios informales o con acceso vehicular precario.

Los distribuidores locales e integradores de automatización (como empresas de robótica en México, Brasil y Colombia que ya venden soluciones de visión y control de movimiento) deben vigilar el lanzamiento de Hyprlabs. Si obtiene financiación de venture capital fuerte, podría licenciar la tecnología de transformación modular a proveedores locales (como Hibot en China o MiR en Dinamarca hacen con AGV). **Para un ingeniero de planta:** si tu distribuidora considera robots de entrega, pregunta qué costo de integración (integración con WMS, señalización, carga), qué SLA de mantenimiento, y qué normativa local (Lima, Bogotá tienen ordenanzas incipientes sobre robots en espacios públicos). La promesa de "sin comisiones" debe validarse contra el costo total de propiedad.

## Qué vigilar a futuro

1. **Ronda de financiación**: anuncios de serie A/B indicarán si el modelo es viable técnicamente y atrae inversión seria.
2. **Pilotos comerciales**: primeros despliegues reales (ciudades, sectores, volúmenes) validarán confiabilidad.
3. **Regulación de robots en espacios públicos**: es variable por ciudad; ofrecer un estándar abierto (como ROS 2, o compatibilidad con estándares de seguridad ISO 13849-1) facilitaría adopción.
4. **Competencia**: Amazon (con Zoox y Prime Air), Waymo (robotaxi después, deliveries), startups de China (Pudu, QinStor) lanzarán soluciones propias.
