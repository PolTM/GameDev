# Auditoría de Tide Engine y propuesta del hito 0.1

7 de diciembre de 2026 · Pendiente de validación por el fundador

¿Puede el jugador subir desde un muelle, caminar y saltar sobre una cubierta que gira, gobernar el barco y volver a tierra con continuidad? Ese recorrido comprueba el riesgo que comparten la exploración, la vida a bordo y los futuros abordajes. Propongo resolverlo con una cápsula y un casco provisional antes de producir animaciones, puertos o misiones.

## Decisiones y discrepancias

| Tema | Qué dicen los documentos | Consecuencia |
|---|---|---|
| Visión confirmada | El fundador quiere un RPG de piratas con vida cotidiana, historia principal y secundarias variadas. Prioriza la credibilidad física y social, con interacciones sistémicas moderadas. Confirma el arranque en solitario y su preferencia por explorar un motor propio incremental. | Evaluar el motor por lo que permite hacer al jugador. La tecnología definitiva sigue abierta. [Registro del fundador](DECISIONS.md) |
| Producto provisional | El diseño presenta la tercera persona y el Caribe de 1715–1725 como rasgos del juego. El registro mantiene abiertos perspectiva, periodo, nombres, mapa y tratamiento de la magia. | Usar una cámara exterior de prueba y un muelle genérico. Año, puerto, aparejo y campaña pueden esperar hasta que condicionen el contenido. [Diseño](GAME_DESIGN.md) · [Investigación histórica](HISTORICAL_RESEARCH.md) |
| Tres alcances bajo nombres parecidos | La «primera demostración» incluye rutinas y un encargo persistente. El MVP añade taberna y NPC. El roadmap define una prueba marítima menor. | Reservar 0.1 para el recorrido muelle–barco–muelle. La taberna y el encargo corresponden a una demostración posterior. Las tres islas y treinta NPC pertenecen al prototipo integrado. [Visión](PROJECT_CONTEXT.md) · [Diseño](GAME_DESIGN.md) · [Roadmap](ROADMAP.md) |
| Orden del trabajo | El calendario de 90 días coloca materiales e inspector antes de integrar físicas. La arquitectura identifica la cubierta móvil como el riesgo central. | Probar el personaje sobre una cubierta con movimiento prescrito inmediatamente después de dibujar la escena. El PBR, glTF, guardado y editor pueden incorporarse después, cuando exista un caso de uso. [Arquitectura](ENGINE_ARCHITECTURE.md) · [Roadmap](ROADMAP.md) |
| Historia y fuentes | La bibliografía mezcla evidencia contemporánea, antecedentes, reconstrucciones y ficción. La guía histórica pide datar, contrastar y clasificar cada reconstrucción. | Declarar el casco como geometría de prueba. Cuando se elija un barco histórico, abrir una ficha con fecha, plano o signatura, dimensiones, grado de certeza y derechos de cada imagen. [Bibliografía](BIBLIOGRAPHY.md) · [Método histórico](HISTORICAL_RESEARCH.md) |
| Escala y calendario | Las ventanas de 90 días, 24 meses y 36 meses son orientativas. Las horas de contenido dependen de presupuesto y equipo futuros. | Ordenar el trabajo por pruebas superadas y estimar fechas cuando se conozcan la disponibilidad semanal y el esfuerzo real de la primera escena. [Roadmap](ROADMAP.md) · [Diseño](GAME_DESIGN.md) |

## Alcance y arquitectura mínima

Una escena reúne un muelle fijo, una pasarela, un casco de fondo plano, una cápsula controlable y una cámara exterior. Se podrá caminar, saltar, tomar y soltar el timón, impulsar el barco, virar, regresar y desembarcar. El empuje manual sustituye provisionalmente al aparejo. La calidad de la navegación a vela requerirá una prueba posterior con viento aparente y maniobras.

La escena tendrá dos modos. Una trayectoria prescrita permite repetir exactamente la traslación y el giro de la cubierta. Un casco dinámico responde al agua y al mando del jugador. Si solo falla el segundo modo, se podrá investigar el equilibrio del barco conservando una referencia fiable del personaje.

La física será la autoridad sobre las poses. Cámara y dibujo interpolarán las mismas dos muestras. La posición local de cubierta permitirá medir deriva. En el punto de apoyo, la velocidad de la superficie incluye la lineal del casco y la contribución angular alrededor de su centro de masas. Al abandonar el apoyo se hereda esa velocidad una sola vez. La simulación se podrá ejecutar sin ventana. El modo visual usará la misma función de altura de agua que la flotación para generar una pequeña malla en CPU.

## Stack comparado

Versiones candidatas para la primera integración. La compatibilidad del conjunto se comprobará al construir el ejecutable.

| Pieza | Elección y alternativa | Versión y licencia |
|---|---|---|
| Compilación y pruebas | C++20 con MSVC x64. C++23 podrá incorporarse cuando una función concreta lo justifique. CTest permite registrar un ejecutable de regresión sin incorporar todavía Catch2 o GoogleTest. | En este PC se identificaron Build Tools 2026 18.3.11520.95, toolset 14.50.35717 y CMake/CTest 4.1.2-msvc8 con generador Visual Studio 18 2026. CMake usa BSD-3-Clause. Build Tools tiene condiciones propias de Microsoft para compilar código de proyecto. [Kitware](https://cmake.org/licensing/) · [Licencias de Microsoft](https://visualstudio.microsoft.com/license-terms/) · [Condiciones de Build Tools](https://visualstudio.microsoft.com/downloads/) |
| Ventana y gráficos | SDL para entrada, ventana y dibujo mediante SDL GPU con backend D3D12 en Windows. Frente a D3D12 directo, reduce el trabajo de infraestructura de la primera escena. Vulkan es la alternativa si otro sistema operativo pasa a ser requisito. Probar un solo backend. | SDL 3.4.22, zlib. Conservar su aviso en distribuciones de fuentes y marcar modificaciones. HLSL se compilaría a DXIL durante el build con el DXC del Windows SDK local 10.0.26100.0, ejecutable 1.8.2502.11. El SDK tiene términos de Microsoft. El ejecutable de prueba llevaría los shaders precompilados. [Versión SDL](https://github.com/libsdl-org/SDL/releases/tag/release-3.4.22) · [Licencia](https://www.libsdl.org/license.php) · [API gráfica](https://wiki.libsdl.org/SDL3/CategoryGPU) · [Windows SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/) |
| Colisiones y personaje | Probar Jolt con casco rígido y `CharacterVirtual`. Expone la velocidad del contacto de apoyo, magnitud que se puede contrastar al saltar de una cubierta en giro. Bullet es la alternativa si una reproducción mínima demuestra una limitación del controlador. | Jolt 5.7.0, MIT, conservar aviso y licencia. Bullet, etiqueta 3.25, zlib salvo componentes con aviso propio. Comparar ambos con la misma trayectoria si falla Jolt. [Versión Jolt](https://github.com/jrouwe/JoltPhysics/releases/tag/v5.7.0) · [Licencia Jolt](https://github.com/jrouwe/JoltPhysics/blob/v5.7.0/LICENSE) · [Controlador](https://jrouwe.github.io/JoltPhysicsDocs/5.7.0/class_character_virtual.html) · [Versión Bullet](https://github.com/bulletphysics/bullet3/releases/tag/3.25) · [Licencia Bullet](https://github.com/bulletphysics/bullet3/blob/3.25/LICENSE.txt) |

Para este recorrido bastan tipos de datos explícitos, registros de texto y pruebas con CTest. EnTT, NVRHI, Dear ImGui, Recast y audio pueden esperar hasta que la escena necesite sus funciones. Al integrar SDL y Jolt, guardar revisión inmutable, hash de descarga, avisos y opciones de compilación junto al proyecto.

## Estructura y orden de implementación

| Paso | Ubicación propuesta | Trabajo y condición de salida |
|---|---|---|
| 1. Arranque | `CMakeLists.txt`, `CMakePresets.json`, `Tests/` | Fijar toolchain y dependencias. Desde una carpeta de build vacía, configurar, compilar y ejecutar una prueba con CTest. Registrar los comandos y versiones efectivos. |
| 2. Muelle | `Engine/Platform/`, `Engine/Rendering/`, `Game/DockTrial/` | Abrir ventana, dibujar muelle y casco, leer controles y repetir una secuencia de entradas registrada por paso de simulación. La cámara exterior debe mostrar el contacto entre cápsula y cubierta. |
| 3. Cubierta móvil | `Engine/Physics/`, `Tests/` | Usar un paso fijo inicial de 1/60 s. Medir traslación, giro y transición de apoyo. Superar las pruebas de deriva y salto con la plataforma prescrita antes de añadir el océano. |
| 4. Navegación | `Simulation/Ocean/`, `Simulation/Maritime/` | Consultar la altura del agua en cuatro puntos del casco, aplicar fuerzas y pares, integrar empuje y giro. Completar la ida y vuelta en agua calma y con una ola repetible. |
| 5. Regresión | `Tests/`, `Game/DockTrial/` | Repetir la ruta con distintas frecuencias de presentación. Entregar ejecutable, revisión, informe de resultados e instrucciones para reproducir los fallos. |

## Criterios de aceptación propuestos

Las tolerancias son propuestas de diseño. Cada ejecución guardará revisión, estado inicial, entradas por paso, parámetros físicos, equipo y primer paso en que se incumpla un umbral.

| Prueba | Criterio observable |
|---|---|
| Reproducción | Configurar y compilar en un directorio vacío con las dependencias fijadas. Ejecutar CTest y abrir la escena con los comandos documentados. |
| Transformaciones | Convertir puntos de local a mundo y de vuelta en una cubierta trasladada y girada. Error máximo de 1 mm en el tamaño de esta escena. |
| Apoyo y salto | En cubierta horizontal prescrita, trasladar a 2 m/s y girar a 15°/s, con el personaje a 2 m del eje. Tras 60 s sin entrada, deriva local máxima de 5 cm. Al saltar, error máximo de 0,1 m/s entre la velocidad horizontal inicial y la esperada en el punto de apoyo. Repetir con giro inverso. |
| Transición | Ejecutar diez embarques y diez desembarques en calma y repetir con ola sinusoidal de amplitud 0,15 m y periodo 4 s. Cero caídas a través de la geometría, reinicios o teletransportes. Inspeccionar cualquier desplazamiento superior a 20 cm por paso durante el cruce y revisar la cámara al cambiar de apoyo. |
| Casco y gobierno | En calma, soltar el casco 10 cm por encima del equilibrio previsto. A los 30 s, error de calado inferior a 5 cm y velocidad vertical inferior a 0,05 m/s. Navegar hasta una boya a 30 m, virar y regresar a la pasarela por control del jugador. Repetir con la ola de prueba y desembarcar. |
| Independencia del render | Repetir las mismas entradas por paso durante 60 s con presentación a 30 y 120 Hz en la misma máquina. Mismo orden de cambios de apoyo y diferencia final de posición inferior a 2 cm. Registrar mediana, percentil 95 y máximo del tiempo de frame a 1080p como primera referencia. |

## Riesgos y decisión al cierre

Ante una deriva, repetir el fallo con movimiento prescrito y registrar cuerpo de apoyo, velocidad del contacto y posición local antes y después del paso. Si solo falla el casco dinámico, comprobar unidades, centro de masas, puntos de flotación y amortiguación. Si las trazas físicas son estables pero la imagen tiembla, revisar juntos el tiempo de interpolación de la cámara y el del casco.

Una escena que supera las pruebas físicas pero resulta incómoda al atracar requiere ajustar maniobra, cámara o pasarela y volver a probar con el jugador. Si el recorrido se sostiene, el siguiente experimento sería la navegación a vela. Si el coste del motor impide llegar a la prueba, la ruta de respaldo del roadmap es conservar el modelo marítimo y evaluar otro entorno de ejecución con el mismo recorrido.

## Validación pendiente

Propongo el PC de trabajo como referencia inicial. Se detectaron Ryzen 7 7800X3D, Radeon RX 9070 XT y aproximadamente 31 GiB de RAM visible. El ejecutable deberá registrar el adaptador elegido, ya que el sistema también enumera gráficos integrados. Corresponde al fundador validar el recorrido, sus tolerancias y Windows como primer destino. Para fechar el hito faltan la dedicación semanal y la experiencia previa con C++ y gráficos 3D. Una vez aprobadas, registrar las decisiones en [DECISIONS.md](DECISIONS.md) con fecha, consecuencias y criterio de revisión.
