# Spain 1936-39 – War of Brothers MP · Changelog

Mod complementario para **Call to Arms – Gates of Hell** que añade multijugador al mod
*Spain 1936-39 – War of Brothers* (Steam Workshop 3015904159).

- **Carpeta:** `Call to Arms - Gates of Hell\mods\war_of_brothers_mp`
- **Requisitos:** el mod original *War of Brothers* activo y **War of Brothers MP cargado después** (debajo en la lista de Mods).
- **No modifica** ningún archivo del Workshop: todo va en este mod aparte, así que las actualizaciones de Steam no lo borran.

---

## [0.14] – 2026-12-10 · Más material del juego base

### Añadido
- **Bando Nacional (Legión Cóndor):**
  - Obús **leFH 18 de 105 mm** (`105mm_lefh18`).
  - Mortero **GrW 34 de 81 mm** (`80mm_sgrw34`).
  - Ametralladora **MG 34 con trípode** (`mg34_lafette`).
- **República (ayuda soviética):**
  - Obús **M1910/30 de 122 mm** (`122mm_m1910`).
  - **Camión de munición GAZ-AA** (`gaz_aaa_supply`): la República no tenía camión de
    suministro y el Bando Nacional sí (`blitz3_art_ammo`).
- Las cinco están en la IA de su bando y tienen nombre en inglés y español.
- **Iconos:**
  - leFH 18 y GrW 34: iconos del mod *Spanish Civil War* (`lefh18early` y `sgrw_34`), con la
    esquina de la esvástica cambiada por la rojigualda.
  - MG 34, obús de 122 mm y camión GAZ-AA: el SCW no tiene icono para ellos, así que llevan el
    del juego base con la cruz alemana o la hoz y el martillo cambiados por la bandera del bando.
- Costes y tiempos ajustados a la escala del mod: obuses 550, mortero 300, MG 34 110 y
  camión de munición 100, como el Opel nacional.

### Corregido
- **T-26 del Bando Nacional sin distintivos** (llevaba la pintura por defecto, con estrellas rojas):
  ahora es un modelo aparte (`entity/wob_mp/tank_light/t26_33_nat/`, clave `t26_33_nat`) con la
  pintura nacional del mod original (`t26_33#nat2`): franja rojigualda en la torre y aspa blanca
  en el techo, como el BT-5 capturado. Textura regenerada con 12 mipmaps. Mismo blindaje, armas,
  tripulación y coste.
- **Hotchkiss y otras ametralladoras sin sonido al disparar:**
  - **Causa:** el juego base movió los sonidos de ametralladora a subcarpetas `Head/` y `Tail/`,
    y quitó `Shared/Maxim_gun`. El mod original seguía apuntando a las carpetas antiguas, así
    que el arma disparaba sin sonido.
  - **Arreglo:** el mod MP trae su propia copia de las armas afectadas (`resource/set/stuff/`),
    con solo la ruta del sonido cambiada; tapa a la del original sin modificarlo:
    - añadido `Head/`: Hotchkiss M1909 y M1922, Lewis, Chauchat, BAR, MG 08/15, MG 08/18,
      Erma MP35, MP 18 y C96 carabina;
    - antes `Maxim_gun`: MG 08 y MG 18 → MG 08 del juego; Vickers → Vickers; Schwarzlose →
      Maxim; Browning M1917 → Browning M1919;
    - erratas: Astra 400 y C96 (`PO8` → `P08`) y fusil T-Gewehr (`3p/PTR` → `d1/PTR`).
  - 19 armas en total; una comprobación automática confirma que todas las rutas existen.
- **Iconos con la esquina extranjera** (hoz y martillo o esvástica) en unidades que ya estaban:
  - República → tricolor: Maxim, Schwarzlose, GAZ-AA con Maxim cuádruple, cañón de 107 mm,
    BT-5 y T-26 de 1931.
  - Bando Nacional → rojigualda: Flak 18 de 88 mm.
  - La esquina se copia de otro icono del mod del mismo bando, en los 4 estados y los 2 tamaños.

### Descartado
- **Maxim en afuste alto** (`maxim_stand`): en el juego base es una posición fija que no se
  puede mover, así que no serviría en multijugador.

### Sin probar
- Nada de esta versión se ha probado aún en el juego (tripulación, munición, compra por la IA).
- `mod.info`: versión 0.14.

---

## [0.13] – 2026-12-06 · Iconos de categoría españoles en la doctrina

### Corregido
- **La vista previa de la doctrina de la República salía con imágenes británicas** (corona,
  soldados y vehículos ingleses), y la nacional con alemanas. Ahora los dos bandos tienen
  iconos de categoría propios, hechos con imágenes del mod *Spanish Civil War* (SCW TEAM):
  - Infantería 1, Infantería 2, Tanques, Vehículos, Doctrina/Oficial, Héroe y Emplazamientos.
  - Para `eng` (República, tricolor) y `ger` (Nacional, rojigualda), en tamaño grande y pequeño,
    con sus 4 estados (normal, encima, pulsado, desactivado).
  - Añadido también `tanks(eng)` / `tanks(ger)`: es el nombre que usan las unidades del mod
    (`b(tanks)`), y faltaba; sin él la columna de tanques seguía saliendo británica.
  - **Ojo:** el juego tenía activada la **copia del Workshop (v0.11)** y no la carpeta local, así
    que estos cambios no se veían. Hay que subir esta versión con el botón *Edit* del subidor
    (o, para probar solo, activar la carpeta local y desactivar la del Workshop).
- **Título de la doctrina sin traducir** (`latest_eng_doctrine` / `latest_ger_doctrine`): ahora
  pone *Ejército Popular de la República* y *Ejército Nacional*.
- **Emblemas extranjeros en iconos de doctrina:**
  - Obús de 120 mm republicano: la esquina soviética pasa a tricolor.
  - Obús de 150 mm nacional: la esquina con esvástica pasa a rojigualda.
  - Aviones *Ataque de Moscas* y *Reconocimiento* (los dos bandos): la hoz y el martillo y la
    cruz alemana se cambian por la bandera del bando. El *Bombardeo de la Legión Cóndor* se deja
    con su cruz alemana.

### Añadido
- **Repositorio Git** para colaborar en GitHub (privado mientras no haya permiso de los autores):
  - `README.md` con instalación, orden de carga, normas para colaborar y créditos.
  - `.gitignore` (temporales y copias) y `.gitattributes` (no tocar finales de línea).
  - La base de datos de Git va **fuera** de la carpeta del mod
    (`Documentos\war_of_brothers_mp_git`); en el mod solo queda un archivo `.git` de una línea,
    para que el subidor del Workshop no suba el historial.

- **Subido a GitHub**: `github.com/Albertv05/war_of_brothers_mp`, público desde el 9-12-2026
  para que el equipo del SCW pueda colaborar (fork y pull request; ver `README.md`).
- **Permiso del SCW TEAM** (SPANISH WARRIOR, 9-12-2026) para colaborar y compartir el repositorio
  con el equipo; anotado en los créditos del `README.md`.

### Sin probar
- Nada de esta versión se ha probado aún en el juego.

---

## [0.12] – 2026-12-06 · Palas y ametralladora Hotchkiss

### Añadido
- **Pala** para la infantería de los dos bandos, para poder cavar pozos de tirador:
  - **Nacionales:** pala alemana (`shovel_ger`) en 30 tipos de soldado.
  - **República:** pala soviética (`shovel_rus`) en 26 tipos de soldado.
  - Pilotos y tanquistas no la llevan, igual que en el juego base.
  - Va al final del inventario, así que no cambia el arma que llevan en la mano.

### Corregido
- **Ametralladora Hotchkiss Mle 1914 (Bando Nacional) no funcionaba:**
  - **Causa:** en el mod original, el arma estaba en un puesto de tipo `mgun_main`, que no usa ninguna ametralladora del juego. Además tenía el enlace al modelo vacío (`LinkBone ""`) y le faltaban `{basic}` y la puntería de ametralladora. La tripulación la manejaba, pero no disparaba.
  - **Arreglo:** el mod MP trae su propia versión, que tapa a la del original sin modificarlo. Mantiene su modelo, munición y blindaje; el arma y las animaciones están configuradas como la Vickers del juego base.
- **BT-5 nacional con estrellas rojas soviéticas:**
  - **Causa:** la copia nacional usaba el modelo del mod original con su pintura por defecto, que lleva las estrellas. El original trae también una pintura nacional (`bt5#nat`), pero no se puede elegir desde el `.def`.
  - **Arreglo:** el `bt5_nat` es ahora un modelo aparte (`entity/wob_mp/tank_light/bt5_nat/`) que usa esa pintura: franjas rojigualdas en la torreta y aspa blanca de identificación en el techo.
  - La textura se ha regenerado con niveles de detalle (12 mipmaps), igual que la del BA-6.
  - Mismo blindaje, armas, tripulación, coste y sonido que antes.
- `mod.info`: versión 0.12.

## [0.11] – 2026-12-06 · Arreglo del nombre del Panzer I

- Se probó a añadir una segunda copia del Panzer I del juego base (`panzer1b_esp`), pero se ha quitado: el Panzer I "Negrillo" del mod original ya funciona y tiene tripulación nacional.

### Preparado para el Workshop
- `mod.info`: descripción nueva con versión y requisitos (solo caracteres que acepta el subidor).
- `preview.jpg`: portada de 512×512 con la tricolor y la rojigualda.
- Se han sacado de la carpeta las notas internas de desarrollo.
- **Corregido:** el subidor del Workshop añadió `{require "Spain 1936-39"}` al `mod.info`. Ningún mod se llama así, así que el juego desactivaba War of Brothers MP ("Falta dependencia"). Se ha quitado; la dependencia se indica en la página de Steam.

### Corregido
- **Nombre del Panzer I "Negrillo":** las comillas del nombre en español no estaban bien escritas en `wob_mp_factions.po` y rompían esa línea.

## [0.10] – 2026-12-06 · Textos, sonido del BA-6 y sanitarios

### Corregido
- **Nombres sin traducir** (salían como *???single_lmg(ger)* o *???mp/ger/1918/artilleryman*):
  - 94 nombres nuevos en inglés y español: unidades del menú, cada tipo de soldado y cada vehículo y cañón del mod.
  - Están en `wob_mp_names`.
  - Los soldados llevan su unidad entre corchetes, por ejemplo *Cabo [Miliciano CNT-FAI]* o *Artillero [Nacional]*.
- **Textos del juego que faltaban** (por ejemplo *mp/scene/hint_armor_thickness*):
  - **Causa:** el mod original incluye una copia antigua de todos los textos del juego, que tapa los añadidos en versiones posteriores.
  - Se han recuperado del juego actual 2917 textos en inglés y 1577 en español (`wob_mp_gamefix`).
  - Si el juego se actualiza y vuelven a salir textos con *???* o con su nombre interno, se puede regenerar.
- **Sonido del BA-6 nacional:** el juego busca el sonido por el nombre del vehículo y la copia nacional no tenía. Ahora usa el del BA-6, igual que el BT-5 y el FT-17 capturados.
- **Icono del sanitario:** era el italiano. Ahora cada bando tiene uno propio, con el fondo de su bandera y una bolsa de sanitario con la cruz roja.

## [0.9] – 2026-12-06 · Apoyo aéreo, francotiradores y arreglos

### Añadido
- **Apoyo aéreo** (doctrinas):
  - **Bando Nacional:**
    - *Bombardeo de la Legión Cóndor:* un Bf 109 lanza bombas de 50 kg. Coste 30, 6 min de espera.
    - *Reconocimiento aéreo:* un Fieseler Storch descubre la zona. Coste 10, 4 min de espera.
  - **República:**
    - *Ataque de cazas soviéticos:* un Yak-1 lanza bombas FAB-50. Coste 30, 6 min de espera.
    - *Reconocimiento aéreo:* un biplano Po-2 descubre la zona. Coste 10, 4 min de espera.
  - **Nota:** el juego no trae aviones de la época (Ju 52, He 111, I-15, I-16, SB-2), así que se usan los más parecidos. Llevan sus distintivos alemanes o soviéticos. La IA no los compra.
- **Pareja de tiradores selectos** para los dos bandos (en destacamentos): un tirador con fusil de mira y un fusilero de observador.
  - El tirador nacional lleva Mauser con mira; el republicano, Mosin con mira.
  - Icono del mod original y nombre en español. La IA también la compra.

### Corregido
- **Pantalla de la partida:**
  - Las alianzas salían como *MP/ALLIANCE/ENTENTE* y *MP/ALLIANCE/CENTRALPOWERS*. Ahora pone *República* y *Bando Nacional*.
  - La bandera británica (y la alemana) de los jugadores se ha sustituido por la tricolor y la rojigualda.
- **Sonido del motor del blindado Bilbao:** el juego no tenía asignado sonido a su modelo. Ahora usa el de los blindados BA.
- **BA-6 sin estrella roja:** las 4 estrellas soviéticas se han tapado con banderas pintadas, conservando la suciedad.
  - El BA-6 republicano lleva la tricolor.
  - El BA-6 capturado nacional es un modelo aparte con la rojigualda.

## [0.8] – 2026-12-05 · Vehículos y cañones nuevos

### Añadido
- **13 unidades nuevas** con modelos que ya trae Gates of Hell (no hacen falta descargas):

  | Bando | Unidad | Coste |
  |---|---|---|
  | Nacional | Antiaéreo Flak 30 de 20 mm (Legión Cóndor) | 190 |
  | Nacional | Cañón de infantería leIG 18 de 75 mm | 320 |
  | Nacional | Cañón Flak 18 de 88 mm (Legión Cóndor), 10 min de espera al empezar | 750 |
  | Nacional | Opel Blitz con Flak 30 | 230 |
  | Nacional | Blindado BA-6 capturado | 270 |
  | Nacional | BT-5 capturado | 520 |
  | Nacional | Renault FT-17 capturado | 200 |
  | República | Ametralladora Maxim | 100 |
  | República | Cañón antitanque de 45 mm | 230 |
  | República | Camión GAZ-AA | 30 |
  | República | GAZ-AA con cuatro Maxim antiaéreas | 150 |
  | República | Blindado FAI | 140 |
  | República | Blindado BA-6 | 270 |

- **IA:** los bots también compran estas unidades.
- **Iconos:**
  - 9 vienen del mod original *Spanish Civil War* (88, Flak 30, BA-6 de los dos bandos, BT-5 y FT-17 capturados, Maxim, GAZ con Maxim y FAI).
  - leIG 18, Opel Blitz con Flak, antitanque de 45 mm y GAZ-AA usan el icono del propio juego.
- **Nombres** en inglés y español.

### Notas
- El BT-5 y el FT-17 capturados se ven con la pintura republicana, porque el juego no deja elegir la pintura por bando.
- El BA-6 republicano, el BT-5 capturado y el FT-17 capturado son copias de los originales con otro nombre, porque cada unidad del menú necesita un nombre propio.
- Los demás vehículos del juego base conservan su modelo y su armamento de serie.
## [0.7] – 2026-12-05 · Más iconos del mod original

### Cambiado
- **11 iconos más** sacados del mod original (no tenía el modelo exacto de todas, así que se ha usado el más parecido):

  | Unidad | Icono usado |
  |---|---|
  | Ametralladora Schwarzlose (República) | Maxim republicana |
  | Pak 36 (ambos bandos) | Cañón antitanque Bofors de 37 mm |
  | Cañón de 107 mm | Cañón pesado soviético |
  | T-26 bitorre | T-26 modelo 1931 (bitorre) |
  | Opel Blitz y camión de munición | Camión Fiat 621 (normal y de munición) |
  | Ford | Camión Fiat 621 sin distintivos |
  | Doctrina obús de 150 mm (Nacional) | Obús alemán sFH 18 (Legión Cóndor) |
  | Doctrina cañón de 120 mm (República) | Obús pesado soviético |
  | Doctrina cañón de campaña (República) | Cañón de 76 mm modelo 1909 |

### Sin cambiar
- **Sanitarios** y **caja de munición:** el mod original no tiene iconos para ellos.

## [0.6] – 2026-12-05 · Iconos españoles del mod original

### Cambiado
- **40 iconos del menú de compra** sustituidos por los del mod original *Spanish Civil War* (SCW TEAM, Men of War: Assault Squad 2), sacados de su `interface.pak`.
  - Fondo con la bandera de cada bando: rojigualda/Falange/Requeté para los nacionales, tricolor/CNT-FAI para la República.
  - Se han reescalado a los tamaños de Gates of Hell (144×72 y 112×48).
  - **Nacionales:** Falange, Requetés, Infantería, Regulares, Legión, Bandera de la Legión, destacamentos (fusil, ametralladora, subfusil, oficial, tanquistas), Hotchkiss, morteros Valero de 50 y 81 mm, cañón de campaña, obús de 105 mm, obús de 155 mm, Bilbao capturado, Panzer I y T-26 capturado.
  - **República:** Milicia CNT-FAI, Ejército Popular, Carabineros, Brigadas Internacionales, compañía de choque, destacamentos (fusil, ametralladora, subfusil, oficial, comisario, tanquistas), mortero de 81 mm, cañón y obús de 76 mm, Bilbao, FT-17 (cañón y ametralladora), T-26, BT-5 y ZiS-5.
- Los iconos anteriores se guardaron en una copia de seguridad antes del cambio.

### Sin cambiar (siguen con el icono provisional)
- Sanitarios, ametralladora Schwarzlose, Pak 36, cañón de 107 mm, T-26 bitorre, Opel Blitz y camión de munición, Ford, caja de munición y las doctrinas de 150 mm, 120 mm y 84 mm.

## [0.5] – 2026-12-05 · Iconos sin cierres del juego

### Corregido
- **Cierre del juego** al abrir el menú de compra: *"File not found – single_tankman(ita)_00.tga"*.
  Los iconos eran accesos directos (`.ebm`) a imágenes que solo existían en el mod original, y el juego no las encontraba desde este mod.
  Ahora las imágenes están **copiadas dentro de War of Brothers MP** con el nombre de cada unidad.
  - `interface/scene/unit_icon/`: 47 unidades (186 imágenes).
  - `interface/scene/unit_icon_small/`: 45 unidades (179 imágenes).

## [0.4] – 2026-12-05 · IA e iconos

### Añadido
- **Scripts de compra de la IA** (antes los bots no hacían nada: *"Module does not exist … NoPurchases"*):
  - `script/multiplayer/units/ger/1918.ger.lua`: Bando Nacional.
  - `script/multiplayer/units/eng/1918.eng.lua`: República.
  - Incluyen escuadras, destacamentos, cañones, vehículos, carros y doctrinas. Se ha comprobado que todas las unidades existen en las listas de tropas.
  - El mod original tenía este script en una carpeta equivocada (`script/multiplayer/<bando>/`) y con unidades de 1918.
- **Retratos de soldados** para los botones de escuadra (`interface/scene/squad/`):
  - 30 retratos generados a partir de los del mod original (insignias con bandera y arma), a 48×48.
  - Cada uno en sus 3 estados: apagado, resaltado y normal.
- **Iconos del menú de compra** para cada unidad, aprovechando imágenes que ya existían:
  - **Infantería nacional:** iconos españoles (fusil, fusil automático, subfusil, ametralladora).
  - **Infantería republicana:** partisanos (milicias), soldados con casco Adrian (Ejército Popular, Carabineros) y voluntarios (Brigadas).
  - **Vehículos y cañones:** T-26, T-26 bitorre, BT-5, FT-17, Panzer I, BA-6 (como blindado Bilbao), Opel Blitz, ZiS-5, Ford, morteros, Pak 36, obuses y cañones de campaña.

## [0.3] – 2026-12-05 · Arreglo del cierre al empezar partida

### Corregido
- **Cierre del juego** al pulsar Empezar: *"No armies to select for player 2 in mode 3"*.
  - **Causa:** cada ejército necesita al menos una unidad de **doctrina** y no tenía ninguna (*"No doctrines found for 1918"*).
  - **Doctrinas añadidas al Bando Nacional:** Bandera de la Legión, obús de 155 mm y obús pesado de 150 mm.
  - **Doctrinas añadidas a la República:** Compañía de choque internacional, cañón de 120 mm y cañón de campaña.
- **Alianzas de Battle Zones** (`games/presets/alliances_generic.inc`): ya no aparecen *Entente* ni *Potencias Centrales*, sino **República** y **Bando Nacional**, con su bandera.

### Eliminado
- Los `light.mi` copiados con los mapas: el juego los leía como misiones y llenaba el log de avisos.

## [0.2] – 2026-12-05 · Facciones españolas

### Cambiado
- **Ejércitos de multijugador:**
  - Las facciones heredadas de un mod de la Primera Guerra Mundial (Imperio Alemán e Imperio Británico, con unidades de 1918) se han sustituido.
  - Ahora son **Bando Nacional** (hueco `ger`) y **República** (hueco `eng`).
  - `set/multiplayer/armies/ger.set` y `eng.set` tienen nombre y bandera nuevos.
  - Las listas de unidades del mod original apuntaban a soldados que no existían.
  - **Contact Mod no tenía nada que ver** con este problema.

### Añadido
- **56 tipos de soldado de multijugador** (`set/breed/mp/{ger,eng}/1918/`), copiados de los soldados de la campaña del mod (`set/breed/spanish_cw`).
- **Bando Nacional:**
  - **Infantería:** Milicia de Falange, Requetés, Infantería (Rgto. Zamora), Regulares y Legión.
  - **Destacamentos:** fusileros, ametralladora ligera, subfusileros, oficial, sanitarios y tanquistas.
  - **Emplazamientos:** ametralladora Hotchkiss, morteros de 50 y 81 mm, Pak 36, cañón de campaña, obús de 105 mm y caja de munición.
  - **Vehículos:** Opel Blitz, camión de munición y blindado Bilbao capturado.
  - **Carros:** Panzer I "Negrillo" y T-26 capturado.
- **República:**
  - **Infantería:** Milicia CNT-FAI, Ejército Popular (46.ª División), Carabineros y Brigadas Internacionales (Dabrowski).
  - **Destacamentos:** los mismos que los nacionales, más un comisario político.
  - **Emplazamientos:** ametralladora Schwarzlose, mortero de 82 mm, Pak 36 capturado, cañón y obús de 76 mm, cañón de 107 mm y caja de munición.
  - **Vehículos:** camiones ZiS-5 y Ford, y blindado Bilbao.
  - **Carros:** Renault FT-17 (cañón y ametralladora), T-26 bitorre, T-26 y BT-5.
- **Banderas** de 32×16:
  - `flag_spa_nacional.tga`: rojigualda.
  - `flag_spa_republica.tga`: tricolor.
- **Textos** en inglés y español para facciones, alianzas, escuadras, vehículos y doctrinas (`localizations/.../wob_mp_factions`).

## [0.1] – 2026-12-05 · Mapas multijugador

### Añadido
- **5 mapas de batalla del mod adaptados al modo Battle Zones** (`resource/map/multi/`):

  | Mapa | Jugadores |
  |---|---|
  | Jarama – La Colina del Suicidio | 2v2 |
  | Ebro – Miravet | 2v2 |
  | Teruel – Ciudad | 3v3 |
  | Teruel – Campo | 4v4 |
  | Madrid – Príncipe Pío | 4v4 |

- **Configuración de cada mapa:**
  - 5 banderas con su zona de captura.
  - Zonas de aparición en los extremos del mapa, mirando hacia el centro.
  - La iluminación y el clima de cada mapa, sacados de sus propios archivos.
- **Nombres de los mapas** en inglés y español.

### Nota
- Los mapas del mod original estaban sueltos en `resource/map/` y sin las banderas ni las zonas de aparición que necesita el multijugador.
- Por eso no aparecían en las partidas multijugador.

---

## Pendiente

- **Posición de las banderas:** se calcularon a partir de las medidas de cada mapa, sin ver el terreno. Hay que revisarlas en el editor (`binaries\x64\call_to_arms_ed.exe`), sobre todo en el Ebro (río) y en Madrid.
- **Iconos que faltan:** sanitarios y caja de munición siguen con icono provisional (ver 0.7). Habría que hacerlos a mano.
- **Permiso del SCW TEAM:** los iconos de 0.6 son suyos. Antes de pasar el mod a otros o subirlo al Workshop, conviene pedirles permiso y citarlos en los créditos.
- **Tripulaciones de los vehículos:** están puestas a ojo (2 en FT-17 y Panzer I, 3 en T-26 y BT-5, 4 en el Bilbao). Hay que comprobar en partida que todos suben.
- **Equilibrio:** costes, tiempos de espera y puntos de mando son una primera versión.
- **Menú pequeño:** en la Brigada Internacional y la compañía de choque no había imagen pequeña con la que enlazar.
- **Para jugar con amigos:** cada jugador necesita el mod original del Workshop y una copia de la carpeta `war_of_brothers_mp` completa en su carpeta `mods`, con los mods en el mismo orden.
