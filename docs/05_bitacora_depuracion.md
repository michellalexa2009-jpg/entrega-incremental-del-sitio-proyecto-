# Bitacora de depuracion

Registra minimo 6 hallazgos. No basta con decir "arregle el codigo". Debes explicar el error, como lo detectaste y como lo solucionaste.

| No. | Error encontrado | Tipo de error | Archivo/linea aproximada | Como lo detecte | Solucion aplicada | Prueba posterior |
|---|---|---|---|---|---|---|
| 1 | El formulario usaba un id incorrecto (`formulario-inscripcion`) | Referencia | `js/app.js` inicio | Al abrir la pagina, el evento no se asociaba al formulario real | Cambie el id para usar `form-inscripcion` y protegi el registro de eventos con validacion | El formulario envio datos sin errores |
| 2 | El boton limpiar ejecutaba la funcion de inmediato | Evento | `js/app.js` inicio | Al cargar la pagina, el formulario se limpiaba sin hacer clic | Pase la referencia de la funcion, no su ejecucion, en `addEventListener` | El boton limpio solo responde al clic |
| 3 | Faltaba `preventDefault()` en el envio | Flujo | `js/app.js` manejo del submit | El navegador recargaba la pagina al enviar | Agregue `evento.preventDefault()` al inicio del manejador | El formulario deja de recargar y procesa la informacion |
| 4 | La validacion de edad estaba invertida | Logica | `js/app.js` validaciones | Un registro valido aparecia como error | Cambie la condicion para rechazar edades menores a 12 | Las pruebas de edad menor y edad valida pasan |
| 5 | El telefono leia el id incorrecto y validaba con una condicion debil | Referencia / tipo | `js/app.js` leerFormulario y validarInscripcion | La consola mostraba valores vacios o incorrectos | Use el id `telefono`, convierti la edad a numero y valide exactamente 10 digitos | Las pruebas de telefono corto y con letras pasan |
| 6 | El correo solo comprobaba dos condiciones separadas | Logica | `js/app.js` validaciones | Algunos correos invalidos no se detectaban correctamente | Reemplace la validacion por una expresion regular simple para formato de correo | El correo invalido ya es rechazado |
| 7 | La confirmacion de datos revisaba una propiedad mal escrita | Referencia | `js/app.js` validaciones | La casilla marcada seguia generando error | Corrigi `acepto` por `acepta` | El registro valido ahora se guarda |
| 8 | El guardado en `localStorage` usaba una variable inexistente | Referencia | `js/app.js` funcion de guardado | La consola mostraba error al intentar persistir | Reemplace `inscripcion` por `inscripciones` | Los registros persisten despues de recargar |
| 9 | El ciclo de la tabla recorria una posicion de mas | Ciclo | `js/app.js` renderizado | Aparecian filas con valores indefinidos | Cambie el limite del `for` a `i < inscripciones.length` | La tabla se pinta correctamente |
| 10 | El `switch` del taller no coincidia con el valor real del select | Control de flujo | `js/app.js` descripcion de talleres | El taller web aparecia como no identificado | Ajuste la opcion del `switch` a `web` | La descripcion del taller web se muestra bien |

## Reflexion final
1. Cual fue el error mas dificil de detectar?
   El mas dificil fue el flujo invertido del formulario, porque el sistema parecia "funcionar" al guardar cuando en realidad estaba aceptando datos invalidos.
2. Que herramienta te ayudo mas: consola, console.log, tests.html o revision manual?
   La consola y `tests.html` ayudaron mas porque mostraron de inmediato los fallos de referencia y validacion.
3. Que aprendiste sobre control de flujos?
   Aprendi que una sola condicion mal planteada puede cambiar por completo el comportamiento del programa.
4. Que buena practica aplicarias en un proyecto real?
   Mantendria validaciones aisladas, nombres de ids consistentes y pruebas automaticas pequenas para detectar regresiones antes de entregar.
