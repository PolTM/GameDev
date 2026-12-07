# Roadmap de producción — hipótesis revisable
Los plazos antiguos de 24 meses para prototipo y 36 para vertical slice eran orientativos para una persona experimentada prácticamente a tiempo completo con reutilización de bibliotecas. No son fechas firmes. Con menor dedicación o formación adicional, ampliar considerablemente. Validar calendario tras primer hito.

| Fase | Ventana orientativa | Resultado / puerta de decisión |
|---|---|---|
| 0 Investigación | Meses 1–2 | GDD, TDD, dirección artística, diseño histórico y decisiones iniciales |
| 1 Motor mínimo | 3–6 | Escena 3D importable, cámara, físicas, guardado, inspector; adelantar prueba de cubierta en movimiento |
| 2 Mar | 7–10 | Barco navegable, física estable, tránsito tierra/mar |
| 3 Mundo abierto | 11–14 | Archipiélago pequeño, streaming, clima y persistencia |
| 4 Sociedad | 15–19 | Puerto de 20–30 NPC, rutinas, economía y memoria |
| 5 Prototipo | 20–24 | Bucle integrado de 30–60 min, movimiento, combate y misiones básicos |
| 6 Vertical slice | 25–36 o más | 2–4 h representativas con pequeño equipo, arte y actuaciones |
| 7 Estudio | Condicional | Recursos, contratación, acuerdos y plan de producción |
| 8 Producción | Varios años | Juego completo, QA, optimización, lanzamiento |

## Primeros 90 días (adaptar al nivel)
Semanas 1–2: definir alcance, entorno reproducible, repositorio, ADRs, aprendizaje C++/3D.
3–4: ventana, input, tiempo, logging, tests, estructura modular.
5–6: cámara, shaders, primer render básico.
7–8: entidades, modelos, transformaciones; prototipo de plano móvil con personaje.
9–10: materiales, iluminación, inspector primitivo.
11–12: físicas, primera superficie de agua y cubierta; integrar, medir y decidir.
No retrasar el riesgo de plataformas móviles hasta que el renderizador sea avanzado.

## Hito 0.1 mínimo (propuesta)
- Compilar y ejecutar en PC de referencia.
- Cámara, escena 3D y un muelle/embarcación de geometría provisional.
- Superficie de agua simple, flotación y control básico.
- Personaje sobre plataforma en movimiento y tránsito tierra/barco.
- Registros, prueba de transformaciones y escena de regresión.
No incluir FFT, miles de NPC, editor complejo o realismo AAA.
Cada tarea tendrá alcance, dependencia, prueba, condición de finalización y estimación después de verificar experiencia/hardware.

## Prototipo integrado
3 pequeñas islas, 2 barcos, unos 30 NPC, puerto, taberna, mercado, almacén, astillero, refugio y 30–60 min narrativos. Una principal, 3 secundarias, encuentro marítimo y tesoro. Arte provisional.
Prueba: hablar con mercader, aceptar encargo, comprar, embarcar, navegar, negociar o combatir, retornar y cobrar; el mundo mantiene continuidad. Prueba adicional: varios días simulados sin intervención del jugador y ver consecuencias coherentes al cambiar suministros.

## Vertical slice
2–3 islas detalladas, un puerto, dos asentamientos, 60–100 agentes, 10 personajes relevantes, 3–5 barcos, 3–5 principales, 8–12 secundarias, 15–20 encuentros, 2–4 h (objetivos de alcance revisables). Dirección artística, voces, animación, audio, estabilidad, pruebas externas y vídeo con gameplay real. Solo ampliar si la demostración emociona y es viable.

## Gestión individual
Distribución orientativa del tiempo: 50% implementación, 20% investigación, 15% pruebas y perfilado, 10% documentación y 5% diseño. Con 25 h semanales durante 46 semanas: 1.150 h/año. Revisar hitos según tiempo disponible y complejidad real.
## Equipo futuro
Dirección creativa/técnica, ingeniería de motor/gráficos/físicas/IA/gameplay, artista técnico, entornos/personajes, animación, narrativa/diseño, audio, QA y producción. Roles combinables al principio. No contratar hasta tener presupuesto y responsabilidades.
## Aplazado
Multijugador, consolas, representación de todo el Caribe, destrucción total, fluidos volumétricos costosos, LLM por NPC, herramientas generalistas y cientos de horas de contenido.
## Puertas
Si falla navegación/personaje móvil, reducir alcance o cambiar solución antes de expandir.
Si motor absorbe todo el esfuerzo, reconsiderar conservar simulación propia sobre un backend/motor comercial.
Si no existe diversión o inmersión, no avanzar hacia producción masiva.
