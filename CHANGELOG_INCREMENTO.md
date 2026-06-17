# CHANGELOG - Incremento Semana 11

## Nombre del proyecto
Incremento funcional: Inscripcion a talleres comunitarios

## Integrantes
Trabajo individual.

## Version entregada
v1.0-semana11

## Funcionalidad agregada o ajustada
Se corrigio el modulo de inscripcion para que permita registrar participantes, validar datos, guardar inscripciones en `localStorage`, mostrar resultados en tabla y actualizar los indicadores superiores. Tambien se ajusto la compatibilidad con `tests.html` para que las pruebas automaticas se ejecuten sin errores.

## Archivos modificados
- [x] index.html
- [x] css/styles.css
- [x] js/app.js
- [x] docs/03_checklist_requisitos.md
- [x] docs/04_matriz_pruebas.md
- [x] docs/05_bitacora_depuracion.md

## Validaciones implementadas
- [x] Nombre obligatorio y minimo de caracteres.
- [x] Edad numerica y mayor o igual a 12.
- [x] Telefono de 10 digitos.
- [x] Correo con formato valido.
- [x] Seleccion de taller.
- [x] Confirmacion de datos.

## Errores corregidos durante la depuracion
- Se corrigieron ids inconsistentes entre HTML y JavaScript.
- Se arreglo el evento del boton limpiar para que no se ejecutara al cargar la pagina.
- Se agrego `preventDefault()` al envio del formulario.
- Se invirtio el flujo de validacion para guardar solo registros correctos.
- Se corrigio la lectura y validacion del telefono y la edad.
- Se ajusto el `switch` del taller y el guardado en `localStorage`.
- Se corrigio el ciclo de renderizado de la tabla para evitar una iteracion extra.

## Pruebas realizadas
- Se probaron registros vacios e invalidos para verificar mensajes de error.
- Se probó un registro valido para confirmar guardado, tabla y resumen.
- Se abrio `tests.html` para validar las pruebas automatizadas.
- Se reviso la consola del navegador para confirmar que no aparecieran errores.

## Reflexion tecnica
La depuracion sistematica permitio encontrar errores de referencia, flujo y validacion sin rehacer el proyecto. Mantener los ids sincronizados, validar tipo y formato de los datos, y probar con casos validos e invalidos evita muchos fallos silenciosos en aplicaciones pequeñas.


