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

## Cómo contribuir

1. Pulsa **Fork** arriba a la derecha para tener tu propia copia del repositorio.
2. Clona tu copia dentro de `Call to Arms - Gates of Hell\mods\war_of_brothers_mp`
   (así el juego la carga directamente y puedes probar).
3. Haz los cambios, pruébalos en el juego y anótalos en `CHANGELOG.md`.
4. Súbelos a tu copia y abre un **Pull request** hacia este repositorio.

Si vas a colaborar a menudo, pide que te añadan como colaborador y podrás trabajar aquí
directamente, en una rama propia.

Los fallos y las ideas se apuntan en la pestaña **Issues**.

## Créditos

- **Spain 1936-39 – War of Brothers**: su autor. Este mod usa y adapta contenido suyo
  (por ejemplo el modelo del BT-5 nacional y la ametralladora Hotchkiss).
- **SCW TEAM** (mod *Spanish Civil War*): iconos de unidades, de categoría y de doctrina.
- **Best Way / Barbedwire Studios**: Call to Arms – Gates of Hell.

### Permisos

- **SCW TEAM**: el 9-12-2026 SPANISH WARRIOR (SCW TEAM) dio el visto bueno a colaborar en este
  mod y a compartir el repositorio con los compañeros que han trabajado en el proyecto
  (entre ellos Nathaniel, que pasó la versión de MoWAS 2 a Gates of Hell, y Stukar, autor del
  multijugador de la versión de MoWAS 2).
- El repositorio es **público** desde el 9-12-2026 para que el equipo pueda colaborar.
