# Registro inicial de decisiones
## Confirmadas por el fundador
- Crear un RPG de piratas con sensación de poder vivir dentro del mundo.
- Inspiración principal: credibilidad de Rockstar y simulación de Warhorse; un toque de sistemas de Larian.
- Historia principal y muchas aventuras secundarias variadas.
- Preferencia por explorar motor propio para flexibilidad, con desarrollo incremental; no se ha aprobado todavía tecnología final.
- El inicio individual obliga a limitar el alcance inicial.

## Propuestas pendientes
- Nombres Tide Engine, Tide Studio, The Devil's Tide; fecha 1715–1725; perspectiva tercera persona; sin magia real.
- C++20/23, bibliotecas candidatas y plataforma Windows.
- D3D12 vs Vulkan; backend y estrategia de físicas/animación.
- Escala, mapa, personaje, historia y formato de misiones.
- Hardware, nivel de experiencia, horas semanales, presupuesto, licencias, distribución, colaboración.
- Alcance y aceptación del hito 0.1 antes de código.

## Riesgos
| Riesgo | Mitigación |
|---|---|
| Personajes sobre barcos móviles | Probar temprano con geometría simple, validar transformaciones e inercia |
| Motor propio se convierte en fin | Medir ventaja, plan de transición a motor comercial con simulación independiente |
| Animaciones costosas | Contextos limitados, biblioteca de animación propia/legal, especialistas después |
| IA impredecible/performance | LOD, depurador, pruebas de larga duración, reglas y límites |
| Economía inestable | Simulación independiente, invariantes, métricas y casos extremos |
| Misiones incoherentes | Eventos tipados, precondiciones, fallbacks y tests |
| Deriva de alcance | Puertas de decisión, lista de aplazados, versiones ejecutables |
| Investigación errónea | Contraste, trazabilidad, grados de certeza y revisión |
| Dependencias y assets | Auditoría de licencias y versiones |
| Calendario irreal | Estimar tras prototipo técnico y revisar de forma periódica |

## Plantilla ADR
ID / Fecha / Estado / Contexto / Alternativas / Decisión / Motivos / Consecuencias / Pruebas / Revisión.
