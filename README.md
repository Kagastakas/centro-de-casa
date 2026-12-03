# Centro de casa

Un programa que funciona siempre en un PC de casa y junta en una sola página web las cámaras, los avisos, los
altavoces Google, la tele, las luces y enchufes, un asistente de voz y un panel en la pared hecho con un móvil viejo.
Todo se queda en tu PC.

Este repositorio solo guarda las **versiones** para instalar y actualizar.

## Instalar

1. Baja **`Instalar.Centro.de.casa.exe`** de la [última versión](https://github.com/Kagastakas/centro-de-casa/releases/latest).
2. Doble clic. Windows puede avisar («Windows protegió su PC») porque el instalador no va firmado: pulsa
   «Más información» y «Ejecutar de todas formas».
3. Elige la carpeta (por defecto `C:\CentroCasa`). Al terminar se abre el asistente, que te guía para elegir qué
   quieres (cámaras, voz, panel…), busca tus aparatos y baja lo que haga falta.

**Qué necesita:** Windows 10 u 11 de 64 bits encendido todo el día, 8 GB de memoria (16 mejor) y disco SSD. Para el
asistente de voz rápido, una gráfica NVIDIA de 4 GB o más (6 GB para la IA en el mismo PC); sin ella funciona, más lento.

## Actualizar

En el centro: **Estado → Mantenimiento → Buscar actualizaciones**. Solo cambia el código: tu configuración, claves,
fotos y modelos no se tocan. Se guarda la versión anterior y, si la nueva no arranca, vuelve sola a la de antes.

Sin internet: copia el `centro-<versión>.zip` en la carpeta `descargas` del centro y pulsa «Buscar actualizaciones».

## Archivos de cada versión

- `Instalar.Centro.de.casa.exe`: el instalador, con el centro dentro.
- `centro-<versión>.zip`: el código, para actualizar.
- `ultima.json`: lo que lee el centro para saber si hay versión nueva.
