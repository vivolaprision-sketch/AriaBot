=====================================================================
  AriaBot v8.2 — Guía de Usuario
  Desarrollado por SMaSeR · 2026
=====================================================================


¿QUÉ ES ARIABOT?
─────────────────
AriaBot es un asistente de automatización diseñado específicamente
para La Prisión. Permite grabar y reproducir secuencias de acciones,
hacer autoclick y acceder a guías y mapas del juego sin salir de la
pantalla.

AriaBot no requiere que La Prisión esté instalada o abierta para sus herramientas generales. Autoturno normal analiza el área visible de la ventana activa; Traición y Multiventana están destinadas a Prison Legacy. Pulsa F12 antes de cambiar de tarea para detener las automatizaciones.


RECOMENDACIONES ANTES DE EMPEZAR
─────────────────────────────────
► Para Multiventana, usa clientes en ventanas y mantén visible el
  cliente activo. Evita que otras aplicaciones tapen los iconos.
  Las secuencias por coordenadas requieren mantener su geometría.

► Si dejas el bot funcionando de forma autónoma, IGNORA el chat del
  juego. Mensajes de otros jugadores pueden provocar que el ratón o
  el teclado queden fuera de posición y desincronicen las secuencias.

► Ejecuta AriaBot como Administrador (el instalador lo hace automáti-
  camente). Si las teclas rápidas no responden, comprueba que tienes
  permisos de administrador.


INSTALACIÓN
────────────
1. Ejecuta AriaBot_Setup.exe y sigue el asistente.
2. Elige la carpeta de instalación (por defecto en Archivos de programa).
3. Opcional: crea acceso directo en el Escritorio y/o en el Menú de Inicio.
4. Al finalizar puedes arrancar el programa directamente desde el instalador.

El programa crea automáticamente en su carpeta de instalación:
  · Secuencias.json  → guarda tus secuencias grabadas
  · hotkeys.json     → guarda tu configuración de teclas rápidas
  · settings.json    → guarda tu configuración de idioma
  · templates\       → carpeta con las imágenes capturadas para secuencias
  · changelog.txt    → historial de cambios (se descarga al actualizar)
  · _update.bat      → archivo temporal que aparece y desaparece durante
                       las actualizaciones automáticas (es normal, no borrarlo)


INTERFAZ PRINCIPAL
───────────────────
La ventana se divide en dos zonas:

  PANEL IZQUIERDO (sidebar)
  · Estado en tiempo real de cada función activa.
  · Leyenda de teclas rápidas configuradas.
  · Acceso rápido a Banderas, Guía y Mapa.
  · Botón ⚙ Opciones para configurar las teclas y el idioma.

  PANEL DERECHO
  · Configuración general (intervalo de autoclick, velocidad del ratón,
    modo one loop, grabación).
  · Imágenes guardadas → gestión de plantillas de reconocimiento.
  · Secuencias de pasos → grabar, editar y ejecutar macros.
  · Log en tiempo real → registro de todas las acciones del programa.


FUNCIONALIDADES
────────────────

1. EJECUTAR / DETENER SECUENCIA (F3 por defecto)
   Inicia la secuencia activa con la tecla rápida y vuelve a pulsarla
   para detenerla. La tecla puede cambiarse desde Opciones y el botón
   principal muestra siempre la tecla asignada.

2. AUTOCLICK CONTINUO (F5 por defecto)
   Realiza clics de forma continua mientras está activo. Configura el
   intervalo en la casilla "Intervalo Autoclick (s)" del panel superior.
   Pulsa de nuevo la tecla para detenerlo.

   BLOQUEAR RATÓN DURANTE AUTOCLICK:
   Activa la casilla "Bloquear ratón al hacer Autoclick" en el panel
   de estado para fijar el cursor en la posición de grabación mientras
   el autoclick está en marcha. Útil cuando otras acciones del sistema
   puedan desplazar el puntero.

3. GRABACIÓN DE SECUENCIAS (F7 por defecto)
   · Pulsa F7 para iniciar la grabación.
   · Realiza las acciones que quieras automatizar (clics, teclas,
     esperas, movimientos de ratón).
   · Pulsa F7 de nuevo para detener la grabación.
   · La secuencia queda guardada y lista para ejecutarse.
   · Puedes tener múltiples secuencias y cambiar entre ellas desde
     el desplegable superior.
   · Cada paso de la secuencia se puede editar: cambiar el tiempo
     de espera, asignarle una imagen de verificación, reordenar o
     eliminar pasos.
   · Puedes añadir pausas estáticas entre pasos con el botón
     "Añadir Pausa Estática" situado junto al botón de ejecución.

4. CAPTURA DE IMAGEN (F8 por defecto)
   Selecciona una región de la pantalla para guardarla como plantilla.
   Estas imágenes se usan como condición de verificación en los pasos
   de las secuencias: el bot comprobará que la imagen está en pantalla
   antes de ejecutar ese paso. Si no la detecta, puede reintentar o
   saltar el paso según configuración.
   · Pulsa Escape para cancelar la captura sin seleccionar nada.
   · Utiliza F8 para crear plantillas desde la pantalla.

5. BANDERAS (F9 por defecto)
   Abre el Generador de Banderas integrado. Incluye los iconos y
   emoticonos originales del juego, colores RGB, gradientes y efectos,
   editor visual y carga rápida de una bandera con doble clic.

6. GUÍA DE LA PRISIÓN (F10 por defecto)
   Abre la guía completa del juego directamente dentro de AriaBot,
   sin necesidad de salir ni cambiar de ventana. Incluye categorías
   de Municiones, Cocina, Química, Joyería, Habilidades, Prendas,
   Mecánica, Costura, Carlito-Coraza y Subir de Nivel.
   Créditos: www.gentelaprision.es

7. MAPA DE LA PRISIÓN (F11 por defecto)
   F11 abre directamente Mapa principal. Mapa antiguo conserva el visor
   clásico con su leyenda, buscador y coordenadas, en la segunda pestaña.
   · En el principal, busca salas, enemigos, NPC u objetos. La búsqueda
     es automática, sin tildes; puedes limitar el nivel de los enemigos.
   · Selecciona un resultado o una sala del mapa para consultar su ficha.
   · Rueda o +/−: zoom; arrastre: mover; Ajustar: ver todo el mapa.
   · Marca una sala como origen y elige otra para Trazar ruta. Por defecto
     no se usan conexiones no confirmadas. Borrar ruta limpia el recorrido.
   · Los datos son comunitarios; las rutas no garantizan acceso ni las
     asociaciones de objetos garantizan botín. Consulta Datos y créditos.
   Créditos del mapa antiguo: www.gentelaprision.es

8. DETENER TODO (F12 por defecto)
   Para inmediatamente las automatizaciones activas, incluido Autoturno. Botón de emergencia.


AUTOTURNO, TRAICIÓN Y MULTIVENTANA
──────────────────────────────────
Autoturno (Ctrl+R por defecto)
· Marca Autoturno o usa su tecla rápida para activar la vigilancia.
  Sin Traición ni Multiventana, detecta ATAQUE en la ventana activa,
  espera 0,30 s y envía Ctrl+R; repite cada 6 s si sigue visible.
  Al cambiar el foco reinicia la espera. No necesita PNG externos.
· Traición: marca esta opción junto con Autoturno en Prison Legacy.
  ATAQUE + OFF en la misma captura envía Ctrl+T (pasar turno).
  ATAQUE + ON, o ATAQUE sin OFF, envía Ctrl+R. OFF u ON aislados
  no autorizan una orden. Sin Multiventana mantiene la cadencia normal.
· Multiventana: marca esta opción junto con Autoturno; Traición es
  opcional. Pon manualmente delante el cliente que tiene el turno.
  Tras una detección válida, emite la orden sin los 0,30 s iniciales.
  Después de emitir correctamente, espera 2 s y pasa al siguiente
  cliente disponible. No cambia por esperar 6 s ni por un envío fallido.
· Aturdimiento: solo en Multiventana, como primera acción de cada
  visita a un cliente, el icono de aturdimiento tiene prioridad sobre
  ATAQUE y Traición y envía Ctrl+T incluso sin ATAQUE. No se repite
  como segunda acción de la misma visita; un envío rechazado no cuenta.
· Las máscaras de salida de combate suspenden la rotación con prioridad
  sobre todas las órdenes. Las casillas siguen marcadas; se reanuda
  con una nueva detección válida cuando las máscaras dejan de verse.
· Limitación actual: no se analizan clientes tapados o en segundo plano.
  Si el personaje activo no tiene turno, selecciona manualmente el que
  lo tenga. No hay salto automático por tiempo.
· Ctrl+R físico (atajo por defecto) desactiva las tres opciones si
  Autoturno está activo; al reactivarlo por tecla solo arma Autoturno.
  Las órdenes generadas por AriaBot no alternan las casillas. F12 detiene
  las automatizaciones. No se garantiza la recepción por el juego.



CONFIGURACIÓN GENERAL
──────────────────────
En el panel superior derecho encontrarás los siguientes controles:

  INTERVALO AUTOCLICK (s)
  Escribe directamente el número de segundos entre cada clic del
  autoclick. Se aplica en tiempo real sin necesidad de reiniciar.

  VELOCIDAD DE DESPLAZAMIENTO DEL MOUSE EN SECUENCIAS
  Barra deslizante que controla la velocidad de movimiento del ratón
  durante la ejecución de secuencias. Centrada por defecto (velocidad
  estándar). Desplaza hacia la izquierda para ir más lento, hacia la
  derecha para ir más rápido.

  SECUENCIA ONE LOOP
  Si está marcada, la secuencia activa ejecutará un único ciclo
  completo y se detendrá sola al terminar. Sin marcar, la secuencia
  se repite en bucle continuo hasta que la pares manualmente.

  VELOCIDAD EXACTA USUARIO
  Actívala antes de grabar para conservar el tiempo real entre acciones.
  No inicia la secuencia ni cambia los tiempos ya grabados.


CONFIGURAR TECLAS RÁPIDAS (⚙ Opciones)
────────────────────────────────────────
Puedes cambiar cualquier tecla rápida por la combinación que prefieras:

1. Haz clic en el botón ⚙ Opciones del panel izquierdo.
2. Haz clic en el botón de la acción que quieras cambiar.
3. Pulsa la tecla o combinación deseada (Ctrl+J, Alt+F, F2, etc.).
4. Si hay conflicto con otra acción el programa te avisará.
5. Haz clic en "Guardar y Aplicar" — los cambios son inmediatos.
6. Con "Restaurar por defecto" vuelves a F3, F5, F7–F12, Ctrl+R.

Las teclas configuradas quedan guardadas en hotkeys.json y se cargan
automáticamente cada vez que arrancas el programa.

Las teclas generadas por AriaBot no ejecutan sus propios atajos, salvo
la parada de emergencia. Durante una grabación, los atajos propios
no se guardan; Ctrl+R del juego se puede grabar.


CAMBIAR IDIOMA (⚙ Opciones)
─────────────────────────────
AriaBot está disponible en Español, Inglés, Francés, Italiano, Alemán y Ruso.
Para cambiar el idioma:

1. Haz clic en el botón ⚙ Opciones del panel izquierdo.
2. En la sección IDIOMA / LANGUAGE, selecciona ES, EN, FR, IT, DE o RU.
3. Haz clic en "Guardar y Aplicar".
4. Aparecerá un aviso indicando que es necesario reiniciar.
5. Pulsa "Reiniciar ahora" para aplicar el cambio inmediatamente,
   o "Reiniciar más tarde" para hacerlo en el próximo arranque.

El idioma elegido queda guardado en settings.json y se aplica
automáticamente cada vez que arrancas el programa.


ASISTENCIA TÉCNICA
───────────────────
AriaBot incluye un formulario de contacto integrado accesible desde
el botón "Contacto" en la parte inferior del panel izquierdo.
Rellena tu nombre, email y descripción del problema y el mensaje se
enviará directamente al desarrollador.


PLATAFORMA CLOUD
─────────────────
AriaBot incluye integración con un servidor para compartir y descargar
secuencias con otros jugadores:

· Publicar Secuencia → sube la secuencia activa al servidor para que
  otros jugadores puedan descargarla.
· Explorar Repositorio → descarga secuencias publicadas por otros
  usuarios y las importa directamente en tu colección.


SECUENCIAS — USO AVANZADO
──────────────────────────
· Puedes crear tantas secuencias como necesites con el botón "+".
· Cada secuencia se guarda automáticamente al cerrar el programa.
· Los pasos soportan: clic izquierdo, clic derecho, doble clic,
  pulsación de tecla, escritura de texto y esperas temporizadas.
· Asignar una imagen a un paso hace que el bot verifique que esa
  imagen está visible en pantalla antes de ejecutarlo.
· Las secuencias se pueden ejecutar en bucle continuo o en un único
  ciclo activando la opción Secuencia one loop.
· Puedes añadir pausas estáticas entre pasos desde el botón situado
  junto al botón de ejecución.
· Para añadir una imagen, utiliza la captura F8.


ARCHIVOS Y CARPETAS GENERADOS
───────────────────────────────
Todos los archivos se crean en la misma carpeta donde está el .exe:

  Secuencias.json   → secuencias grabadas (copia de seguridad recomendada)
  hotkeys.json      → configuración de teclas rápidas
  settings.json     → configuración de idioma
  templates\        → imágenes capturadas para verificación en secuencias
  Mapa.png          → imagen del mapa (se actualiza automáticamente)
  changelog.txt     → se crea/actualiza al recibir una actualización
  readme.txt        → esta guía (se actualiza automáticamente)
  _update.bat       → archivo temporal durante actualizaciones (se borra solo)
  AriaBot_new.exe       → archivo temporal durante la descarga de una actualización
                      (se convierte en AriaBot.exe al finalizar)
  _updates\        → copias del EXE anterior y estado de reparación


ACTUALIZACIONES AUTOMÁTICAS
───────────────────────────
AriaBot comprueba al arrancar si hay una actualización. Acepta el aviso
para descargarla, instalarla y reiniciar el programa. Al primer inicio
se reparan los recursos oficiales (mapa, manuales, historial, icono y OCR).
Se conservan secuencias, plantillas, atajos, ajustes y desinstalador.
La copia del EXE anterior queda en _updates. Si la reparación falla,
consulta el log y vuelve a abrir AriaBot.


CRÉDITOS
─────────
Guías y recursos del juego proporcionados por:
  www.gentelaprision.es
  — La referencia en español para todo lo relacionado con La Prisión.

=====================================================================
