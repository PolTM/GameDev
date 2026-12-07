# Technical Design Document — propuesta para validación
## Principio
Motor híbrido propio: control de arquitectura, simulación y herramientas; integrar bibliotecas para infraestructura no diferencial. Separar estado, simulación y representación. Priorizar PC Windows al principio; consola y multiplataforma posterior. No existe código implementado todavía.

## Stack candidato
C++20/23, CMake, SDL3, EnTT, Jolt Physics, Recast/Detour, Dear ImGui, glTF, HLSL si se elige D3D12, DirectX 12 o Vulkan (seleccionar uno inicialmente), NVRHI opcional, RenderDoc/PIX, Tracy, Catch2 o GoogleTest, Git. Audio inicialmente sencillo; evaluar FMOD/Wwise después. Validar licencias, compatibilidad y costes antes de incorporar.
## Módulos
- Core: tiempo, logging, memoria, tareas, plataforma, entradas, matemáticas, ECS, recursos y serialización.
- Render: backend gráfico, recursos GPU, shaders, materiales, iluminación, sombras, culling, render graph, postprocesado, océano, atmósfera.
- Physics: cuerpos rígidos, colisiones, restricciones, consultas, controlador de personaje, daños.
- Ocean: oleaje Gerstner inicial, FFT después, consultas CPU/GPU coherentes, viento, corrientes, espuma.
- Maritime: fuerzas aerodinámicas e hidrodinámicas aproximadas, flotabilidad, equilibrio, timón, vela, carga, amarre, colisiones, daños e inundaciones.
- World: partición espacial, terreno, vegetación, streaming asíncrono, LOD, coordenadas globales, clima, día/noche.
- Human/Society: percepción, necesidades, rutinas, decisiones, memoria, relaciones, reputación, delitos, facciones.
- Motion: esqueletos, blend trees, root motion, IK, alineación contextual, motion matching posterior, reacciones físicas.
- Economy: inventarios, producción, consumo, rutas y precios.
- Narrative: eventos, condiciones, objetivos, consecuencias, diálogo, herramientas y validación de misiones.
- Studio: inspector, editor de escena, materiales, barcos, terrenos, NPC, economía, misiones y depuración.

## Datos y ejecución
Entidades con ID estable persistente separado de handles ECS temporales. Ejemplos: barco (Transform, RigidBody, Buoyancy, Sails, Hull, Inventory, Crew, Damage); NPC (Transform, Controller, Animation, Health, Needs, Memory, Personality, Inventory).
Cada sistema declara lecturas/escrituras y dependencias. Empezar con ejecución sencilla y verificable. Paralelizar tras perfilado.
Simulación física con paso fijo y render interpolado; IA y economía con intervalos propios o eventos. Ejemplo orientativo: físicas próximas 60 Hz, render 60 FPS objetivo, IA 2–10 Hz, economía cada pocos segundos, entidades lejanas mediante eventos y actualizaciones agregadas. No son garantías.

## Riesgo central: barcos como mundos móviles
Barcos con transformaciones de referencia propia. Convertir posiciones, orientaciones y velocidades entre coordenadas locales y globales. El movimiento del personaje debe acompañar a la cubierta, conservar velocidad lineal y angular relevante al saltar o abandonar la superficie, soportar rampas, escaleras y transiciones entre barcos y muelles. No asumir que un simple parenting resuelve físicas.
Navegación local del NPC sobre cubierta; enlaces de abordaje dinámicos con validación geométrica. Prueba en mar calmado y tormenta moderada. Sin jitter, penetraciones graves, teleportaciones o saltos de cámara repetibles.

## Océano y física
Modelo de superficie consultable por los barcos y coherente con render. Flotabilidad inicial mediante puntos de muestra; evaluar fuerzas, torque, masa, centro de gravedad y amortiguación. Curvas de rendimiento de velas en función del viento aparente, ajuste, tipo de barco y carga. Evitar simular cada molécula o tabla. Daños por zonas, inundación agregada, piezas de destrucción seleccionadas. Documentar unidades, signos y límites.

## Simulación persistente
Separar datos permanentes de actores renderizados. Tres niveles: completo cercano, reducido regional, abstracto distante. Promoción/despromoción conservando estado, inventario, objetivos y posición coherente. Guardado versionado, instantáneas y registro acotado de eventos; recuperación y migraciones. Probar equivalencia razonable antes/después de descargar regiones.
NPC: Utility AI inicialmente con reglas explícitas; GOAP solo donde sea útil. Memoria limitada y conocimiento localizado. Interacciones reservables mediante slots, cancelación, recuperación y prioridades. Depurador debe explicar por qué se eligió una acción.
Economía inicial: alimentos, agua, madera, tela, herramientas, munición y ron. Conservación de cantidades, límites de existencias, eventos de transporte. Evitar inflación/escasez incontrolada mediante pruebas prolongadas.
Narrativa: eventos tipados, condiciones y efectos; idempotencia y manejo de NPC ausentes, muertos o misiones interrumpidas. Separar guion de lógica física.

## Render y herramientas
Empezar con PBR básico, iluminación directa, sombras, cámara estable. Después streaming, geometría GPU-driven, iluminación global, vegetación, atmósfera y reflejos según necesidades. No intentar clonar Nanite/Lumen. Añadir render graph cuando la complejidad lo justifique.
Tide Studio empieza como inspector Dear ImGui, no editor general completo. Herramientas se desarrollan a medida que existe el flujo de trabajo que deben resolver.

## Estructura de carpetas
Engine/{Core,Mathematics,Platform,Entities,Rendering,Resources,Physics,Animation,Audio,Navigation,World,Persistence}
Simulation/{Ocean,Maritime,Human,Society,Economy,Narrative}
Studio/, Game/, Assets/, Shaders/, Tools/, Tests/, ThirdParty/, docs/

## Calidad
Compilación reproducible, dependencias fijadas, análisis de licencias, tests unitarios e integración, escenas de prueba, perfilado CPU/GPU y registros de regresiones. Seleccionar hardware de referencia antes de fijar presupuestos de rendimiento. Medir frame time, picos, memoria y errores; evitar promesas de FPS sin pruebas. Diseñar acciones y transiciones interrumpibles.
