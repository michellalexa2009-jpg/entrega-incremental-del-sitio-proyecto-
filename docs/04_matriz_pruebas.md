# Matriz de pruebas

Completa la columna Resultado y Evidencia.

| ID | Escenario | Datos de entrada | Resultado esperado | Resultado obtenido | Estado | Evidencia |
|---|---|---|---|---|---|---|
| P01 | Cargar pagina | Abrir index.html | Sitio carga sin errores visibles | La pagina abre correctamente, muestra el formulario, la tabla y los indicadores. | Verificado | `evidencias/01_consola_error_inicial.png` |
| P02 | Consola inicial | Abrir consola | No hay errores despues de corregir | La consola permanece limpia al cargar la pagina. | Verificado | `evidencias/07_consola_sin_errores.png` |
| P03 | Formulario vacio | Clic en guardar | Muestra errores y no guarda | Se muestran mensajes de validacion y no se agrega ningun registro. | Verificado | `evidencias/04_formulario_invalido.png` |
| P04 | Nombre corto | Nombre: Lu | Rechaza por nombre menor a 3 caracteres | El sistema rechaza el registro y avisa que el nombre es muy corto. | Verificado | `evidencias/04_formulario_invalido.png` |
| P05 | Edad menor | Edad: 10 | Rechaza por edad menor a 12 | El sistema bloquea el registro por edad insuficiente. | Verificado | `evidencias/04_formulario_invalido.png` |
| P06 | Telefono corto | 300123456 | Rechaza por longitud incorrecta | El sistema rechaza el telefono por no tener 10 digitos. | Verificado | `evidencias/04_formulario_invalido.png` |
| P07 | Telefono con letras | 30012abc67 | Rechaza por caracteres no numericos | El sistema rechaza el telefono por contener letras. | Verificado | `evidencias/04_formulario_invalido.png` |
| P08 | Correo invalido | laura_correo | Rechaza por formato de correo | El sistema rechaza el correo por formato invalido. | Verificado | `evidencias/04_formulario_invalido.png` |
| P09 | Sin taller | Taller vacio | Rechaza por no seleccionar taller | El sistema no permite continuar hasta seleccionar un taller. | Verificado | `evidencias/04_formulario_invalido.png` |
| P10 | Sin confirmacion | Acepta: no marcado | Rechaza por falta de confirmacion | Se muestra el mensaje de confirmacion requerida. | Verificado | `evidencias/04_formulario_invalido.png` |
| P11 | Registro valido | Datos completos correctos | Guarda y muestra en tabla | El registro se guarda, aparece en la tabla y se limpia el formulario. | Verificado | `evidencias/03_formulario_valido.png` |
| P12 | Resumen | Dos o mas registros | Actualiza indicadores superiores | Los contadores superiores reflejan los registros guardados. | Verificado | `evidencias/06_resumen_actualizado.png` |
| P13 | Taller popular | Dos registros del mismo taller | Muestra taller con mayor demanda | El resumen identifica el taller con mas registros. | Verificado | `evidencias/06_resumen_actualizado.png` |
| P14 | Limpiar | Clic en limpiar | Limpia formulario sin borrar tabla | El formulario se reinicia y la tabla permanece intacta. | Verificado | `evidencias/02_codigo_corregido.png` |
| P15 | Borrar todo | Clic en borrar registros | Elimina registros y actualiza resumen | Se eliminan los datos, la tabla queda vacia y los contadores se actualizan. | Verificado | `evidencias/05_tabla_registros.png` |
| P16 | Pruebas automaticas | Abrir tests.html | Pruebas en verde | Todas las pruebas basicas aparecen aprobadas. | Verificado | `evidencias/08_tests_aprobados.png` |
| P17 | Vista movil | Reducir ancho o usar celular | Interfaz legible y usable | La interfaz se adapta y mantiene lectura clara en pantalla pequena. | Verificado | `evidencias/09_vista_movil.png` |
