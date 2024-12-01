# Integrantes

1. Isaac Alejandro Blanco Amador [i.blancoa@uniandes.edu.co](mailto:i.blancoa@uniandes.edu.co)
2. Raúl José López Grau [rj.lopezg1@uniandes.edu.co](mailto:rj.lopezg1@uniandes.edu.co)
3. Neider Fajardo Hurtado [n.fajardo@uniandes.edu.co](mailto:n.fajardo@uniandes.edu.co)
4. Juan Camilo Mora Garcia [jc.morag12@uniandes.edu.co](mailto:jc.morag12@uniandes.edu.co)

# DAKI

En la siguiente tabla, vamos a realizar el ejercicio de la retrospectiva correspondiente al trabajo de las 8 semanas del curso, siguiente le formato DAKI.
Para este ejercicio, se realiza una sesión en donde cada integrante aporta una o varias ideas en cada uno de los ítems del cuadro y entre todos intentamos generar una o varias ideas generales que contengan los aportes de cada integrante.

Si bien consideramos que los resultados del equipo son más que aceptables, reconocemos la importancia de una mejora continua de forma tanto individual como grupal, por lo que orientamos el ejercicio a los puntos que nos permitan mejorar la calidad del trabajo y los tiempos de entrega.

| **Drop** |**Add** |
|----------|----------|
| Dejar el trabajo para el fin de semana de la entrega, pues esto disminuye el tiempo dispnible para corregir imprevistos. | Plantear una reunión al iniciar una iteración(semana de trabajo) para tener claro el alcance y la responsabilidad de cada integrante. |
| No planear de forma individual un horario de trabajo que se ajuste con el horario de los demás integrantes. | Hacer una revisión final para identificar los fallos durante el desarrollo de la iteración. |
| Ya que cada integrante debe aportar valor al trabajo final del equipo, es importante que cada uno se prepare y estudie el material de la semana para realizar el aporte esperado.  | Tomar un tiempo en equipo para revisar los resultados de la anterior entrega, para revisar estrategias de mejora. |

| **Keep** | **Improve** |
|----------|----------|
| El compromiso y sentido de pertenencia de los integrantes para apoyar en las diferentes actividades.   | Definir las actividades y las fechas de entrega, que permitan tener tiempo para solucionar posibles bloqueos. |
| El liderazgo de los integrantes para tomar y distribuir tareas según las capacidades.   | Definir criterios del alcance de las actividades, que permitan tener un panorama claro para saber si se cumple con las tareas en su totalidad. |

# Sobre las Herramientas

## Playwright

- Gran ergonomía en su configuración y runner se pueden pasar opciones como `--headed` `--workers` `--repeat-each N` y muchas más que permiten dar una visión general de como están las pruebas y concentrase en una en específico. También destacamos la configuración de `playwright.config` permitiendonos configurar proyectos y muchas más opciones.
- Disponibilidad para reproducir escenarios complejos, como el registro, autenticación o espera de una respuesta lo que permite que prácticamente cualquier escenario funcional (al menos en la aplicación bajo pruebas) pueda reproducirse usando la herramienta.
- Instalación muy sencilla
- Excelente code completion
- Documentación muy buena
- Debugging y reportes excelentes, screenshots on fail, lo que permite que los resultados de las pruebas puedan integrarse con otras herramientas o artefactos de código para hacer una estrategia más potente, como se pudo evidenciar en la ejecución de VRT y de Data Validation.
- La herramienta requiere un manejo de errores cuidadoso, puesto que es posible que se produzcan fallos los test (generalmente porque un selector no se encuentra dentro del tiempo de respuesta máximo). Esto implica que es necesario o bien que se supervise la ejecución de pruebas para corregir los errores en la medida que se presenten o bien (lo recomendable) que se estructure la ejecución de pruebas dentro de un contexto que tenga un manejo de errores configurado, para indicarle a la maquina que continúe el proceso en caso de error.

## ResembleJS

- Sencilla su implementación
- Readme del proyecto entendible.
- Herramienta muy contrastada
- Nos brinda el porcentaje de diferencia de las imágenes. Cosa que no teníamos con pixelmatch y por eso nos tocó migrar.
- La gran precisión de la herramienta se puede convertir en una desventaja pues hay cambios sutiles que corresponden más a diferencias de estilo (cambios en márgenes, en tamaños de fuente, etc) por lo que lo recomendable es darle un margen de tolerancia a los test que permita admitir este tipo de diferencias dentro de un test exitoso.

## Github Actions

- Muy fácil de configurar
- Mucha documentación
- Gratis para lo que usamos
- Feedback loop al momento de hacer cambios al código.
- Aunque no es un escenario común, se pueden presentar errores particulares  en los actions distintos a los que se presentan en las ejecuciones locales de código, por lo que es importante familiarizarse con la herramienta para poder solucionar sus errores si se presentan. 