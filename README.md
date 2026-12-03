# HYBRID MFD

#                                                                                                          ◈ PRÓXIMAMENTE ◈

HYBRID MFD es una aplicación comunitaria para Star Citizen. El Companion de Windows reúne datos de la nave y del personaje. La aplicación Android añade pantallas MFD táctiles y un mando Bluetooth asignable en el juego.

Esta página reúne la información de la beta antes de su distribución. La descarga prevista será un único ZIP con `Hybrid-MFD.exe` y `Hybrid-MFD.apk`. El código fuente se mantiene privado para dificultar la clonación.

## Vistas previas

**Gestión de energía** recorre las 16 paletas del visor. Las cifras de IR, EM, sección transversal, salida y batería son ilustrativas. En la aplicación esos campos esperan lecturas verificadas.

![Gestión de energía con varias paletas y datos simulados](mfd-gestion-de-energia.gif)

**Los nueve MFD en color RSI** recorren todas las pantallas de cabina, con el modelo 3D de la F7A en Escudos y Estado propio. Las lecturas son simuladas.

![Los nueve MFD en color RSI con la F7A en 3D](mfd-rsi-f7a.gif)

**Hybrid Companion en Android** recorre sus once pestañas y abre una ficha de Contratos. Valores, eventos y nombres de ejemplo son simulados.

![Hybrid Companion en la tablet con datos simulados](hybrid-companion-tablet.gif)

## Qué incluye

- **Personaje y nave.** Salud, oxígeno, hambre, sed, pulso, temperatura, aUEC y los instrumentos disponibles de la nave.
- **Cabina.** Gestión de energía, estado propio, escudos, armamento y configuración. Las lecturas dependen de la compilación del juego y del asiento.
- **Diagnóstico.** Escáner anatómico, contratos aceptados, historial PVP, 40 gestos, BOARD, controles de armas, misiles y torretas, armamento y eventos.
- **REC y minería.** Búfer de la ventana del juego para clips alrededor de una muerte detectada y overlay de firmas RS para minería y salvamento. Ambas funciones se activan desde la aplicación.

## Hasta cuatro pantallas por Wi-Fi

1. En Windows, abre **Ajustes → Enlace**, selecciona la IP privada del PC y pulsa **Iniciar enlace**.
2. Conecta la tablet a la misma red. Introduce en la APK la dirección que aparece en Windows y su código temporal. Puedes dar un nombre a la pantalla.
3. Usa **Vincular tablet** para generar un código independiente para cada pantalla auxiliar. **Ajustes → Tablets** lista hasta cuatro dispositivos y permite quitar uno individualmente.

La primera tablet vinculada queda como **principal** y es la única que presenta el joystick Bluetooth **HYBRID** a Windows. Conserva su rol si se desconecta. Las otras pantallas reciben los datos por Wi-Fi y pueden abrir páginas distintas.

### Emparejar el mando principal

En la tablet principal, abre **Conexión → Vincular Bluetooth** y permite que Android muestre el dispositivo. En el PC, usa **Bluetooth y dispositivos → Agregar dispositivo → Bluetooth**. Comprueba el mando HYBRID con `joy.cpl`. En **Star Citizen → Joystick/HOTAS** selecciona la acción que quieres asignar y pulsa el botón de la tablet.

Exporta tu perfil de controles antes de cambiar de equipo o probar una actualización. El ID de cada botón HYBRID es fijo. Star Citizen puede cambiar el número de ranura del joystick al detectar los periféricos en otro orden. [Guía de perfiles de Star Citizen](https://support.robertsspaceindustries.com/hc/en-us/articles/360000183328-Create-export-and-import-custom-profiles)

## Actualizaciones

**Ajustes → Versiones** muestra la versión del Companion y las compilaciones de Android detectadas. Cuando esté habilitado el canal público de distribución, **Comprobar versión** consultará GitHub y **Actualizar** descargará el ZIP verificado, sustituirá el EXE y reabrirá el Companion con sus ajustes.

Si hay una APK más nueva, Android comprobará su identidad y su firma y pedirá confirmación. La opción **Conexión → Actualizar APK** está en la tablet. Para conservar los datos, instala la actualización sobre HYBRID con la misma firma. Los cambios de interfaz servidos por el EXE llegan por Wi-Fi.

## Aviso de Windows

### El ejecutable de prueba carece de firma Authenticode. Microsoft Defender SmartScreen puede mostrar un aviso de aplicación desconocida al abrir un EXE descargado.

[Cómo funciona SmartScreen](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation)
