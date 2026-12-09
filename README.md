# Spain 1936-39 – War of Brothers MP

Mod complementario para **Call to Arms – Gates of Hell** que añade **multijugador (Battle Zones)**
al mod *Spain 1936-39 – War of Brothers* (Steam Workshop 3015904159).

- 5 mapas: Ebro (Miravet), Jarama, Teruel (pueblo), Madrid (Príncipe Pío) y Teruel (campo).
- Dos bandos españoles con IA: **Bando Nacional** (ranura `ger`) y **República** (ranura `eng`).
- Unidades, iconos y textos en español.

Versión actual y cambios: ver [CHANGELOG.md](CHANGELOG.md).

## Instalación para jugar

1. Suscríbete en Steam a *Spain 1936-39 – War of Brothers*.
2. Copia esta carpeta en `Call to Arms - Gates of Hell\mods\war_of_brothers_mp`
   (o haz `git clone` directamente ahí), o suscríbete a la versión del Workshop.
3. En el menú **Mods** del juego, el orden de carga debe ser:
   1. Contact Mod (si lo usas)
   2. Spain 1936-39 – War of Brothers
   3. **Spain 1936-39 – War of Brothers MP** (el último, debajo de los demás)
4. En multijugador, **todos los jugadores** necesitan los mismos mods en el mismo orden.

## Normas para colaborar

- **No se modifican los archivos del Workshop** (`steamapps\workshop\content\400750\...`).
  Todo cambio va en esta carpeta: un archivo aquí con la misma ruta sustituye al del mod original.
- **Cada cambio se anota en `CHANGELOG.md`**, en español y con número de versión.
- **No usar alias `.ebm`** a imágenes de otros mods: copiar la imagen como archivo propio.
- `mod.info` en UTF-8 sin BOM y sin línea `require` (si el nombre no coincide exacto, el juego
  desactiva el mod con "Falta dependencia").
- Para subir al Workshop: `binaries\x64\call_to_arms_workshop.exe`, botón **Edit**.
  Nunca usar "Edit mod.info".
- Trabaja en una rama propia y abre un *pull request*; prueba en el juego antes de pedir la fusión.

## Créditos

- **Spain 1936-39 – War of Brothers**: su autor. Este mod usa y adapta contenido suyo
  (por ejemplo el modelo del BT-5 nacional y la ametralladora Hotchkiss).
- **SCW TEAM** (mod *Spanish Civil War*): iconos de unidades, de categoría y de doctrina.
- **Best Way / Barbedwire Studios**: Call to Arms – Gates of Hell.

> Este repositorio es privado mientras no haya permiso expreso de los autores de
> War of Brothers y del SCW TEAM para redistribuir su contenido.
