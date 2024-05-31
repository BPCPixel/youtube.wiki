CANAL: BPCPixel Youtube https://youtube.com/@bpcpixel?si=zmwF3yo1jI3-N_xT


Para empezar a programar en linux puedes hacerlo de varias formas, de la forma en la que yo te enseño será en una maquina virtual con el sistema operativo de UBUNTU. 

***

Video tutorial: https://youtu.be/mhuv8n-lqWE?si=6jmgSwZHwIidZkVD

• Lo que necesitas:
1. INSTALAR VIRTUAL BOX
2. Descargar Imagen ISO de Ubuntu (la última versión)
3. Crear una maquina virtual en Virtual Box con la Imagen ISO que acabas de descargar.
4. Configurar maquina virtual de acuerdo a tus necesidades.

***
Video tutorial: https://youtu.be/VDCC66Ua3V4?si=2hfnpnZwmBxQ5Na4

• Configuración Básica de Linux
1. Asignar resolución a tu maquina virtual
2. Cambiar el idioma a Inglés (si es que se tiene en otro lenguaje)
3. Configuraciones adicionales del sistema (Personalización)

***

• Setup para programar en lenguaje c con Geany:
1. Abre la terminal en Actividades o con ctrl+alt+T.
2. Instala Geany y gcc: 
 `sudo apt install geany`
 `sudo apt install build-essential`
3. Configura las preferencias de Geany:

  3.1. Abre las preferencias con ctrl+alt+P.

  3.2. En la pestaña de Keybindings, establece `Switch to Editor` como F1 y confirma la sobrescritura, luego `Switch to VTE` como F2 (VTE es la terminal incorporada).

  3.3. En la pestaña Terminal, marca `Follow path of the current` file. La terminal ahora cambiará automáticamente de ruta después de abrir un nuevo archivo.

  3.4. (opcional) En General -> Miscellaneous, desmarca `Beep on errors`.

  3.5. (opcional) En Editor, cambia `Comment toggle marker` a una cadena vacía o un solo espacio.

3.6. (opcional) En Editor > Display, desmarca `Stop scrolling at last line` y `Long line marker Enabled`.

4. Abre cualquier archivo C++ en Geany, ve a `Build` -> `Set Build Commands` y copia las siguientes flags.

Compilar (F8): `gcc -std=c11 -Wshadow -Wall -o "%e" "%f" -O2 -Wno-unused-result`

Construir (F9): `gcc -std=c11 -Wshadow -Wall -o "%e" "%f" -g -fsanitize=address -fsanitize=undefined -D_GLIBCXX_DEBUG`

Si obtienes errores de compilación, intenta cambiar de c11 a c99 y/o eliminar los sanitizadores (dos flags de fsanitize).

5. Abre el archivo `~/.bashrc` y descomenta la línea `#force_color_prompt=yes` para obtener una terminal colorida en Geany.
 
En el mismo archivo, agrega la línea `ulimit -s 2000123` para establecer el límite de pila a alrededor de 2GB. Reinicia Geany (o tu PC) o ejecuta 
`source ~/.bashrc` para activar el cambio.


Pasos opcionales que utilizo:

9. Oculta la barra de herramientas y la barra lateral desmarcándolas en `View`.

10. Abre la configuración del sistema (esquina superior derecha de la pantalla) y marca `Auto-hide the Dock` en la pestaña Dock.

11. Descarga el tema Monokai desde https://www.geany.org/download/themes/, cambia el color del comentario a `comment=#FF00FF` y aplícalo en View > Change Color Scheme.

12. Si los guiones bajos no son visibles para algunos tamaños de fuente, usa `[styling]\nline_height=0;2;` (https://github.com/geany/geany/issues/1387).

Más información y detalles:

• Puedes instalar cosas usando el Centro de Software o escribiendo un comando en la terminal, generalmente `sudo apt install nombre_programa`. Esto debería mostrarse si simplemente escribes `geany` `(Comando 'geany' no encontrado, pero se puede instalar con: sudo apt install geany)` . Si esto no funciona, generalmente busco en Google `ubuntu cómo instalar nombre_programa desde la terminal` y seguir las instrucciones.

• `Comment toggle marker` se refiere a un carácter especial agregado a los comentarios creados con el atajo ctrl+E en Geany. El valor predeterminado `~`  significa que las líneas comentadas se verán como `// ~ int a = 2 + 2;` . Está bien deshacerse del carácter ~.

En Preferencias -> Interfaz, puedes cambiar la posición de la terminal de Geany (y la ventana de mensajes) entre abajo y derecha.


Actualizado: MAYO 30, 2024
