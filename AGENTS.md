# Firmware RP2040 para Neptuno+

Ejecuta los comandos desde la raíz de este repositorio. El objetivo de Neptuno+
es `mistusb`, definido en `build/CMakeLists.txt`. Su imagen es
`build2/mistusb.uf2`, la ruta que usa `mkrelease.sh` al empaquetar la versión.

## Actualizar MiST

`mist-firmware/` es un submódulo Git. La rama `ZXMicroJack` de
`https://github.com/delgrom/mist-firmware.git` contiene la adaptación para
RP2040 sobre `cd_consoles`. El repositorio principal fija un commit concreto
del submódulo.

1. Comprueba `git status --short` y, si el submódulo está inicializado,
   `git -C mist-firmware status --short --branch`. Conserva cualquier cambio local
   antes de cambiar de revisión. En un clon nuevo, inicializa el submódulo con
   `git submodule update --init -- mist-firmware`. Si el clon ya tenía
   configurada la URL antigua del submódulo, sincronízala con
   `git submodule sync -- mist-firmware` antes de actualizarlo.

2. Para compilar una revisión ya publicada de la adaptación, con el submódulo
   limpio, descarga la rama y selecciona su último commit:

   ```sh
   git -C mist-firmware fetch https://github.com/delgrom/mist-firmware.git refs/heads/ZXMicroJack
   git -C mist-firmware switch --detach FETCH_HEAD
   git -C mist-firmware log -1 --oneline
   ```

3. Si hay cambios nuevos en MiST, intégralos primero en `cd_consoles`. Incorpora
   la revisión resultante a una rama de trabajo basada en `ZXMicroJack` y
   resuelve allí los conflictos con el port a RP2040. Conserva el soporte de
   Mega CD y PlayStation, la lectura BIN/CUE de varios archivos y los cambios de
   plataforma. Consulta también `mist-firmware/AGENTS.md`.

4. Si vas a publicar la actualización del repositorio principal, publica
   primero el commit del submódulo en el fork configurado en `.gitmodules`.
   Registra el nuevo puntero con `git add mist-firmware`. Así un
   clon del repositorio principal podrá recuperar el commit que compilaste.

## Compilar Neptuno+

Usa CMake 3.12 o posterior, un compilador ARM `arm-none-eabi`, Pico SDK
`1.5.1`, Pico Extras `sdk-1.5.1` y TinyUSB `0.18.0` dentro de
`$PICO_SDK_PATH/lib/tinyusb`. La receta `docker/Dockerfile` prepara TinyUSB con
los archivos locales `docker/usbh.c` y `docker/cdc/`. Si preparas el SDK fuera
de Docker, copia esos mismos archivos a
`$PICO_SDK_PATH/lib/tinyusb/src/host/usbh.c` y
`$PICO_SDK_PATH/lib/tinyusb/src/class/cdc/`, respectivamente. La biblioteca
`picosynth/libpicosynth.a` se incluye en el proyecto.

Con `PICO_SDK_PATH` y `PICO_EXTRAS_PATH` apuntando a sus directorios:

```sh
cmake -S build -B build2
cmake --build build2 --target mistusb --parallel
```

También puedes preparar la imagen desde la raíz con
`docker build -t picobuild3 docker` y ejecutar solo el objetivo de Neptuno+:

```sh
docker run --rm -v "$PWD:/work" -w /work \
  -e PICO_SDK_PATH=/pico/pico-sdk -e PICO_EXTRAS_PATH=/pico/pico-extras \
  picobuild3 bash -c 'cmake -S build -B build2 && cmake --build build2 --target mistusb --parallel'
```

Si alternas entre una compilación local y Docker, usa un directorio de
compilación distinto en la raíz o vuelve a configurar en un `build2` limpio.
La caché de CMake guarda rutas absolutas del SDK y del proyecto. Mantén el
directorio como hijo de la raíz para que las rutas relativas a `drivers/` y
`picosynth/` se resuelvan.

## Verificar el UF2

```sh
test -s build2/mistusb.uf2
strings build2/mistusb.uf2 | grep -E '^v2\.17AN\+-[0-9]{8}$'
arm-none-eabi-nm build2/mistusb.elf | grep -E ' (megacd_poll|psx_read_cd|cue_track_file)$'
```

La etiqueta para esta versión base tiene el formato `v2.17AN+-AAAAMMDD`.
La fecha se genera al compilar `mistusb`. El ELF debe contener los tres
símbolos indicados. El objetivo habilita `HAVE_MEGACD`, `HAVE_PSX` y
`CUE_MULTI_FILE`.

Antes de publicar, comprueba en la Neptuno+ el arranque, el menú y los mandos.
Prueba el montaje y cambio de disco, una imagen con varios BIN, una transición
de pista de datos a audio y el guardado de Sega CD con cores compatibles.
