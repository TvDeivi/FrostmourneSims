# Historial de FrostmourneSims

## v0.1.61 Beta

- Añadidos 35 efectos de activación manual de abalorios Live con valores y tiempos de reutilización propios. Corregidos avisos de armas con pasivos y la línea errónea de penetración de armadura de Augurio de ruina. Classic se conserva.

## v0.1.60 Beta

- Corregidas 1.741 fichas por ID exacto de Live, incluidos 106 niveles de objeto, poder de ataque a distancia, bonus permanentes, daño de armas, bonus de ranura y requisitos de profesión. Se conservan las estimaciones de procs y las reglas de fase.

## v0.1.59 Beta

- Fase 2 permite una sola Stormjewel de pesca en todo el equipo, ninguna gema épica normal y hasta tres Ojos de dragón con Joyería. Gear, Batch, BiS Finder y los optimizadores aplican los límites confirmados. Los personajes guardados conservan sus IDs.
- BiS Finder evita cortes normales estrictamente inferiores de igual color y atributos, respetando alternativas de caps. Las sugerencias físicas respetan la fase 2. Los magos nuevos usan el equipo del preset Fuego P2.
- Sustituidas las seis fichas T8 heredadas pendientes mediante capturas de la enciclopedia de Frostmourne. Gracias a @perseo894-sudo por #4 y #5.
- Corregido el cruce de auras entre personajes al simular en paralelo, incluido Reign of the Dead.

## v0.1.58 Beta

- Embersoul y Doomhammer vuelven a aparecer como armas base. Una etiqueta de procedencia hacía que se ocultaran como mejoras.
- Corregidas 62 piezas T8 por ID Live, incluidas las importaciones de Feral. Recuperado el poder de ataque a distancia en otras seis piezas de Cazador. Faltan datos Live para seis fichas heredadas.
- Gracias a @perseo894-sudo por comunicar #5 y #6.

## v0.1.57 Beta

- Batch y BiS Finder muestran una configuración de solo lectura con la distribución de Equipo. Alterna entre el original y el finalista, filtra las ranuras modificadas o pulsa una pieza destacada para ver ambas copias.
- Los indicadores distinguen cambios de objeto, gema y encantamiento. Se reutilizan los tooltips locales y se muestran los materiales agrupados con sus iconos disponibles.
- La lista compacta de finalistas indica diferencias y estado estadístico. Los intervalos, estadísticas y detalles técnicos se pueden desplegar. Sin cambios en los cálculos de búsqueda ni combate.

## v0.1.56 Beta

- BiS Finder reutiliza Adaptive de Batch para cruzar configuraciones completas, explorar sinergias y mantener candidatos aleatorios. Los filtros permiten fijar IDs exactos.
- Ligera, Equilibrada, Profunda y Personalizada separan la exploración de las iteraciones finales. Al cancelar se conservan hasta cinco muestras preliminares. Equipar requiere una acción explícita.
- Los resultados indican presupuesto y duplicados. La comprobación independiente mide la incertidumbre del DPS y no garantiza el óptimo global. Se mantienen los límites de fase, profesiones y mejoras.

## v0.1.55 Beta

- Equipo, Batch y BiS Finder comparten una fase guardada. Los perfiles nuevos empiezan en la fase 2. Todas las fases permite comparar entre etapas. Los catálogos futuros son provisionales.
- La fase 2.5 incluye la previsión de ToC 10 y 25 normal para Ruinas de Karazhan. Quedan fuera las versiones heroicas. La fase 2 conserva Epic +1 de T7 y una sola joya de tormenta.
- Batch conserva las copias importadas y excluye de la búsqueda las que quedan fuera de fase. Los resultados identifican la fase y advierten sobre efectos legendarios incompletos.

## v0.1.54 Beta

- Batch y BiS Finder separan los cambios de objetos, ranuras y encantamientos. Muestran diferencias de estadísticas, conjuntos y meta. El resumen distingue lo que ya está instalado en las copias disponibles de las aplicaciones necesarias. No cuenta materiales sueltos ni estima precios.
- Se distinguen mejoras y pérdidas significativas de los resultados inconcluyentes. Batch tiene en cuenta las comparaciones múltiples. Antes de gastar oro, compara la magnitud de la diferencia con los cambios necesarios.
- Puedes validar una alternativa frente al equipo inicial con semillas emparejadas nuevas, progreso y cancelación. Se mantienen el orden de búsqueda y el personaje activo. Resultados compactos y controles de Batch en español.

## v0.1.53 Beta

- Adaptive en Batch explora combinaciones alrededor de varios equipos simulados, cruza grupos de ranuras y reserva parte del presupuesto para exploración aleatoria. Busca transiciones de conjuntos, compensaciones de índices, armas, abalorios y procs. Presupuestos Light, Balanced, Deep y Custom. Quick y Exhaustive siguen disponibles por separado.
- La optimización opcional de gemas reutiliza estados compactos y conserva las copias originales como alternativas. Las gemas y encantamientos nuevos respetan la fase del servidor. Cada etapa emplea un intervalo de semillas separado.
- Los resultados comparan la mejor alternativa con el equipo actual mediante DPS, porcentajes, cambios por ranura, estadísticas calculadas, bonus de conjunto, incertidumbre y tiempos. Una búsqueda por muestreo puede omitir el óptimo global. BiS Finder y las mecánicas de combate permanecen sin cambios.

## v0.1.52 Beta

- Batch estima las combinaciones antes de validar gemas, cede el control durante la preparación, admite cancelación y envía lotes acotados a WebAssembly. Quick y Adaptive identifican las búsquedas por muestreo y repiten los finalistas con otra semilla. Exhaustive comprueba todas las combinaciones legales de equipo o explica por qué no puede completarlas. La optimización opcional por EP conserva también las copias originales.
- Las mochilas conservan gemas, encantamientos y cantidades exactas independientemente de las sugerencias del catálogo. Se excluyen herramientas de profesión. Se mantiene el formato del exportador 2.1.0.
- Gracias a @perseo894-sudo por [#3](https://github.com/TvDeivi/FrostmourneSims/issues/3) y [#4](https://github.com/TvDeivi/FrostmourneSims/issues/4). En T8 se ofrecen mejoras Epic +1 documentadas de T7. Los rangos +2 a +5 quedan fuera incluso al incluir fases desconocidas. El límite conjunto de una Stormjewel por equipo en T8 es provisional y sigue pendiente de corroboración independiente en Live. No se aplica a todas las gemas épicas.
- BiS Finder incorpora controles en español e inglés, nombres de especialización legibles, diagnósticos avanzados y validación de gemas sobre el equipo completo. La calidad por sí sola no determina la selección.

## v0.1.51 Beta

- Batch aparece junto a Gear y BiS Finder. Setup agrupa las piezas equipadas y las candidatas por ranura con sus IDs reales, gemas, encantamientos, nivel de objeto y tooltips locales. Permite buscar por nombre, ID, conjunto o nivel e importar favoritos y mochilas de FrostmourneExporter 2.1.0.
- El equipo actual sirve de referencia. Se comparan las combinaciones legales distintas con los talentos, glifos, beneficios y rotación activos. Cada copia ocupa una sola ranura. Se distinguen las variantes, los encantamientos y la posición de las gemas. La optimización opcional añade pruebas según los pesos EP y conserva las combinaciones originales.
- Results muestra la referencia, las mejores comparaciones y sus diferencias emparejadas. Equip carga el conjunto exacto y devuelve las piezas desplazadas a la selección de trabajo. Se conserva la captura de las mochilas. Si la selección excede el límite del navegador, Batch lo indica antes de calcular una clasificación parcial.

## v0.1.50 Beta

- FrostmourneExporter 2.1.0 añade dos botones a /fme. Exportar equipo conserva el código de personaje anterior y la ruta Import > Addon. Exportar mochilas lee el equipo de la mochila principal y las cuatro bolsas que llevas encima. Se excluyen el banco y los objetos equipados.
- Import > Importar mochilas guarda el inventario en este navegador para la especialización abierta. Puedes consultar los objetos por ranura, eliminar copias individuales y actualizar la lista con una nueva importación. Cada copia conserva el ID exacto de su variante y mejora, sus gemas en orden y su encantamiento.
- Use saved bags carga las copias compatibles en Batch solo al pulsarlo. Los IDs desconocidos permanecen visibles y quedan fuera del cálculo. Importar las mochilas conserva el equipo activo, los talentos, los glifos, los beneficios, la rotación y los ajustes del personaje.

## v0.1.49 Beta

- Corregido el fallo al equipar el arco #32336 con Guerrero o Pícaro. Se conservan sus atributos. La restitución requiere una barra de maná y un impacto a distancia acertado.
- BiS Finder puede comparar el cambio simultáneo de gema y encantamiento durante el refinamiento. Participan también las ranuras secundarias, la hebilla y las ranuras activas de herrería. La semilla reparte el mismo presupuesto entre las ranuras permitidas.
- Los candidatos repetidos dejan libre presupuesto para otras pruebas. Las parejas de anillos o abalorios únicos incompatibles quedan fuera de la búsqueda. El equipo original se conserva como referencia.

## v0.1.48 Beta

- Recuperados entre 14 y 50 puntos de penetración de armadura en 16 armas, incluida Granizada #440491. El motor usa el índice permanente del hechizo Live y conserva los valores de las armas que ya lo incluían.
- Ilusión #42988 admite uso explícito por APL. El escudo dura seis segundos y absorbe hasta 1500 puntos de daño. Al desaparecer devuelve 1500 de maná a quien utilice este recurso. Reutilización de cinco minutos.
- Rabia del gladiador #442989 suma 35 puntos de crítico por acumulación hasta tres veces durante 12 segundos en modo estimado. El cliente indica un 50 %. Los eventos elegibles se heredan de la carta base y siguen pendientes de verificar. El modo estricto omite el proc.

## v0.1.47 Beta

- Habilitadas las 30 mejoras Epic restantes (+1 a +5) de seis familias, incluidas las de Golpe de cruzado y Ola de sanación. Las 420 mejoras capturadas conservan su ID exacto. Algunas siguen sin fase de apertura confirmada.
- El talismán Forethought usa las curas capturadas. El modo estimado hereda el requisito de crítico y los 45 segundos de reutilización interna. El estricto omite ese proc. Los cristales de hielo vivo se pueden activar manualmente sobre un aliado.
- BiS Finder aplica los mismos límites de gemas al equipo inicial y a los cambios. Tiene en cuenta la mano secundaria obligatoria antes de elegir el arma y prueba umbrales de conjunto con ranuras distintas disponibles.

## v0.1.46 Beta

- BiS Finder se incorpora como pestaña experimental a todos los simuladores DPS individuales. Usa el motor WebAssembly local con el personaje, talentos, glifos, profesiones y condiciones de combate activos.
- Permite filtrar por fase e ID exacto, incluir mejoras con desbloqueo pendiente de confirmar, comparar gemas y encantamientos, pausar y cancelar. Al reiniciar la misma búsqueda en la misma pestaña se reutilizan los lotes completados.
- La selección y la comparación final frente al equipo actual usan muestras distintas. Se muestran el mejor conjunto encontrado, su incertidumbre, alternativas, avisos y exportación JSON con los IDs exactos. La búsqueda es limitada y no garantiza el óptimo matemático.

## v0.1.45 Beta

- Corregidos los bonos de daño base de Sigil of Awareness para Death Strike, Scourge Strike y Obliterate con las reglas de Frostmourne. Sus cinco etapas Epic aplican los valores individuales del cliente, también visibles en los tooltips locales.
- Aspect of the Viper devuelve maná al acertar con Volley en Frostmourne. Multi-Shot y Volley conceden una devolución por grupo de impactos simultáneos. La duración exacta del cooldown interno del servidor sigue pendiente. Se conserva el comportamiento de Classic.

## v0.1.44 Beta

- Incorporada la revisión del Sacerdote Sagrado de Frostmourne con Unbroken Faith, Lightwell automático y su glifo, y Divine Hymn con la reutilización de Test of Faith.
- Actualizados los coeficientes de sanación, costes de maná, Serendipity, Holy Concentration y el escalado del espíritu. Las asignaciones de talentos y las importaciones existentes conservan su compatibilidad. Se preservan las reglas de Classic.

## v0.1.43 Beta

- Actualizados los enlaces de inicio y del simulador para usar GitHub y las incidencias de FrostmourneSims, incluidos los informes de fallos.
- Retirado el enlace a Discord y añadido el monograma oficial de PayPal con el texto «Support the project». Los enlaces del proyecto tienen tooltips en inglés y se abren de forma segura en una pestaña nueva.
- Conservados los créditos de WoWSims, la licencia MIT y el acceso identificado a sus descargas de escritorio Classic.

## v0.1.42 Beta

- Incorporadas 370 mejoras Epic de banda de +1 a +5 con sus IDs exactos y datos del cliente Live. Revisadas 20 fichas existentes, incluidas nueve que pasan de estimadas a corroboradas.
- Actualizado el motor con 80 perfiles de abalorios y reliquias por ID, entre ellos Ilustración del Alma de Dragón, Maldición de muerte, Tañido siniestro y Marca de Norgannon. Las reglas estimadas de activación siguen identificadas.
- Treinta mejoras capturadas permanecen deshabilitadas hasta validar sus efectos. Ascended II y III quedan fuera de esta actualización.

## v0.1.41 Beta

- Las familias de mejoras de banda utilizan la tabla de IDs y etapas del cliente Live.
- Ambos selectores muestran deshabilitadas las mejoras con datos pendientes. Estas mejoras no se pueden equipar ni simular.
- Añadidas regresiones para los IDs exactos de `/fme`. Si falta la ficha de una mejora, el importador indica su ID y conserva el equipo anterior.

## v0.1.40 Beta

- Restaurados 18 efectos de abalorios mediante vínculos exactos entre objeto y hechizo de Frostmourne, incluidas variantes Epic de la Fiesta de la Cerveza. Los disparadores y las recargas estimados conservan su clasificación.
- Restaurado poder de ataque, poder de ataque a distancia o poder con hechizos permanente y verificado en 77 fichas de arma. Se mantienen los IDs exactos.
- Los procs de daño del manejador común aciertan al objetivo que los desencadenó. Añadidas pruebas dirigidas y una auditoría de armas legendarias, armas con efectos y abalorios por ID.

## v0.1.39 Beta

- Thunderfury aplica al objetivo principal la ralentización de ataques documentada en el cliente. Comparte la categoría de ralentizaciones no acumulables.
- Cambiar de arma a distancia recalcula el daño directo y normalizado de la munición del Cazador. La excepción de Thori’dal solo se aplica mientras está equipado.
- Las especializaciones raciales de armas de fuego del Enano y de arcos del Trol actualizan el crítico a distancia al cambiar de arma. Cada iteración restaura el arma y el bonus originales.

## v0.1.38 Beta

- Thunderfury aplica el perjuicio de cada rebote al objetivo acertado. Thunderfury y Shadowmourne solo generan nuevos procs mientras están equipadas, también al equiparlas desde el conjunto alternativo.
- Ashtongue Talisman of Lethality usa los puntos de combo que gasta el remate.
- El selector y el diagnóstico de equipo señalan efectos sin simular, parciales y sin confirmar. La auditoría amplía la cobertura funcional de armas legendarias, armas con efectos especiales y abalorios.

## v0.1.37 Beta

- Recuperados efectos omitidos en 21 IDs exactos de abalorios Epic y Ascended de 14 familias. Cada variante conserva sus asociaciones de objeto y hechizo. Las reglas de proc heredadas siguen marcadas como estimadas.
- Las auras personalizadas usan nombres e identificadores de icono de los datos locales del cliente. El selector muestra los rangos Epic y Ascended y mantiene visibles los objetos con fase sin confirmar al aplicar el filtro.
- Gracias a UltimateScrumMaster por documentar los efectos omitidos y los fallos de interfaz relacionados en la incidencia #2.

## v0.1.36 Beta

- Nibelung responde al ID exacto del bastón activo, conserva los guardianes ya invocados y permite invocarlos al Sacerdote Punición. Las versiones normal y heroica usan distintos IDs de hechizo.
- El golpe extra de Armata deja de consumir una tirada del efecto que lo generó.
- Añadidos un inventario por ID de armas y abalorios y pruebas dirigidas de Nibelung, Armata, Shadowmourne y Val’anyr. Los disparadores y las recargas heredados siguen identificados como estimados.

## v0.1.35 Beta

- Magia negra recalcula el siguiente ataque automático en el instante en que caduca la celeridad.
- Añadidas regresiones con dos armas encantadas y para la caducidad independiente de un abalorio de activación manual, un abalorio acumulativo y un proc de encantamiento.

## v0.1.34 Beta

- Simulate, Batch y EP comprueban los requisitos conocidos de profesión de objetos, encantamientos y gemas, incluidas las armas alternativas. La caché Live aportó los requisitos de 48 IDs exactos.
- Batch tiene en cuenta cuántos candidatos se compararon antes de destacar una diferencia. El modo rápido conserva el aviso de resultados preliminares.
- La configuración inicial de Druida Feral tanque selecciona Herrería para su ranura adicional de muñeca.
- Las importaciones esperan a que termine de cargar la configuración guardada para conservar un personaje importado nada más abrir la página.

## v0.1.33 Beta

- Los importadores de 80 Upgrades y Wowhead Gear Planner cargan el catálogo local complementario antes de validar el equipo.
- 80 Upgrades conserva las ranuras de gema vacías. Wowhead conserva las ranuras exactas del equipo, incluida la del segundo abalorio.
- Al cargar un archivo se sustituye el texto ya escrito en la ventana de importación. Los fallos se muestran como errores de importación.

## v0.1.32 Beta

- Batch y las comparaciones de encantamientos muestran intervalos emparejados del 90 % respecto al equipo actual. Cuando el intervalo incluye cero, el resultado se marca como no concluyente. El modo rápido identifica sus resultados como preliminares.
- Las páginas publicadas versionan las solicitudes del worker y WebAssembly para evitar que la interfaz nueva cargue un motor anterior de la caché.
- Drenaje de sangre deja de generar cargas al retirar la última arma encantada. Las cargas existentes de Reserva de sangre y la recarga interna mantienen sus tiempos.

## v0.1.31 Beta

- Batch y EP reutilizan un catálogo de equipo de solo lectura por solicitud, reduciendo el trabajo de preparación y las asignaciones de memoria.
- Los objetos equipados, las gemas, los encantamientos y los efectos temporales mantienen su estado por simulación. Se conservan los IDs exactos y los resultados con semilla fija.

## v0.1.30 Beta

- Batch y los pesos de estadísticas generan las métricas que utilizan sus comparaciones. El indicador de progreso lee directamente el DPS y HPS acumulados.
- Simulate conserva el detalle del combate. Batch y Simulate devuelven las mismas métricas resumidas y muestras por iteración con equipo y semilla iguales.

## v0.1.29 Beta

- Las val'kyr de Nibelung se preparan cuando está equipado el bastón normal o heroico. Ambas versiones conservan sus hechizos y parámetros.
- Nueva regresión para cambios de conjunto de armas con Piedra rúnica de Mjolnir y Rabiar activos.

## v0.1.28 Beta

- Los efectos de los conjuntos Puños de furia y Hojas gemelas de Azzinoth se activan al completar el conjunto y se desactivan al cambiar a otra arma. Azzinoth conserva su cooldown interno.
- Los efectos activos de Rabiar recalculan su penalización de armadura al cambiar de arma y conservan el poder de ataque y la expiración de cada mano.
- Batch usa un orden estable de candidatos y respeta el paralelismo de Go configurado. Los ataques automáticos del guerrero funcionan sin APL.

## v0.1.27 Beta

- Fuego solar y Escarcha de alma aplican su poder con hechizos por escuela mientras están equipadas las armas encantadas.
- Los encantamientos que controlan cada mano comparten un controlador. Rabiar conserva sus efectos separados por mano.

## v0.1.26 Beta

- Guardar y recargar la configuración conserva Fuerza como referencia de EP.
- Los cambios de arma reevalúan la gema meta, el bonus de ranura, las estadísticas pasivas, los multiplicadores críticos y la activación de sus procs existentes. Cada iteración recupera el equipo y las estadísticas iniciales.
- Los encantamientos de daño de arma se aplican al arma equipada. Batch deduplica las ranuras vacías al final sin perder la posición de las gemas instaladas.

## v0.1.25 Beta

- Batch evalúa la activación de la gema meta para cada equipo y comprueba ranuras, gemas únicas, joyería y encantamientos exclusivos de profesiones cuando el catálogo los identifica.
- Batch conserva los cambios de equipo al preparar combinaciones y crea solicitudes completas para las simulaciones en curso. Todas las comparaciones de una misma operación usan la misma semilla.

## v0.1.24 Beta

- Batch comprueba las competencias con armas cuerpo a cuerpo y los talentos de cada configuración. Empuñadura de titán habilita las armas compatibles en la mano secundaria y Mejora requiere Doble empuñadura para usar un arma en esa ranura.
- La simulación conserva las posiciones exactas de la mano secundaria, los anillos y los abalorios cuando la primera ranura está vacía.
- La importación de bolsas conserva las posiciones de las gemas, traduce los alias de encantamiento al ID de efecto y avisa cuando faltan datos o son incompatibles.

## v0.1.23 Beta

- Batch exige dos entradas de inventario para comparar un arma en ambas manos y aplica la restricción de equipo único a las familias de armas de Frostmourne.

## v0.1.22 Beta

- Los intervalos de EP se expresan en unidades del peso de referencia seleccionado. La referencia equivale exactamente a 1 EP.
- Los pesos de estadísticas muestran la incertidumbre de las simulaciones emparejadas. Cruzar un cap con la misma respuesta entre semillas deja de ensanchar artificialmente el intervalo.
- Batch detiene la generación de combinaciones de equipo al cancelar. Las solicitudes que exceden el límite existente devuelven un error.

## v0.1.21 Beta

- Doomhammer puede activarse al equiparlo mediante un cambio de armas. Los pulsos de Choque de llamas dejan de activarlo mientras se usa otra arma.
- Arma vorágine recalcula la frecuencia por golpe con la velocidad de las armas equipadas después del cambio, también con cuatro piezas de Rompemundos.

## v0.1.20 Beta

- Golpe de tormenta comprueba los procs de las dos armas cuando ambas impactan. La tirada inicial deja de generar una oportunidad extra.
- Corrupción ignora el crítico al calcular pulsos y renovaciones sin Pandemia. Las canalizaciones pueden ejecutarse sin APL.
- Algalon cambia de plano al tanque con el quinto Golpe de fase aunque no se haya configurado un tanque de reserva.
- Nuevas regresiones de poder rúnico, Corrupción, Drenar alma, Palabra de sombras: dolor y Arma vorágine.

## v0.1.19 Beta

- El Glifo de Punición solo aumenta el daño si el objetivo de Punición está afectado por Fuego Sagrado.
- Nuevas regresiones de Fuego Sagrado con varios objetivos y del valor de bloqueo que otorga el T8 de Paladín Protección.

## v0.1.18 Beta

- Simulate, Batch y EP permiten detener las simulaciones activas y volver a ejecutarlas sin recargar la página.
- Congelación cerebral dura 15 segundos y se consume con el lanzamiento potenciado. Un proyectil que ya está en vuelo no puede gastarla.
- Nuevas regresiones de los bonus T8 de energía y Ruptura de Hoja del Terror y de daño de Rompemundos con Lengua de Fuego.

## v0.1.17 Beta

- Fe retorcida y el Glifo de Tortura mental comprueban Palabra de sombras: dolor en el objetivo del hechizo. El bono deja de acumularse entre objetivos. Explosión mental activa Reposición solo si impacta a un objetivo con tu Toque vampírico.
- Las simulaciones con semilla automática la conservan entre iteraciones. Las semillas explícitas siguen produciendo resultados reproducibles.
- Nueva regresión de Luz estelar, Poder de tormenta y Chamuscado de Hodir en ambos tamaños de banda.

## v0.1.16 Beta

- Simulación, Batch y EP mantienen el worker ocupado hasta terminar y liberan las funciones de progreso al recibir el resultado.
- Un fallo al cargar WebAssembly muestra un error. La siguiente solicitud puede iniciar otro worker sin recargar la página.
- Nueva regresión del conjunto T8 de Paladín Reprensión en los tres modos.

## v0.1.15 Beta

- Volver a aplicar Bomba viva ya no provoca una explosión anticipada.
- Golpes de barrido dura 30 segundos. El golpe copiado aplica una sola vez la armadura del objetivo secundario y se registra sin alterar el recuento de lanzamientos.
- Nueva regresión para los dos disparos gratuitos y la recarga compartida de Bloquear y cargar del Cazador Supervivencia.

## v0.1.14 Beta

- El equipo y Batch comparten las reglas de disponibilidad de Live. Si se confirma que una variante está ausente de Live, puede excluirse del selector y conservar su ID exacto en personajes importados y equipos guardados.
- Cuando no hay una variante equipada o recordada, el selector prioriza una variante observada en Frostmourne. Los dos IDs de Meteorite Whetstone constan en el cliente Live y siguen disponibles.

## v0.1.13 Beta

- El selector recuerda la última variante de cada familia para el personaje y la configuración actuales. Si un filtro la oculta, exige elegir explícitamente otra variante.
- Los equipos guardados y las importaciones conservan sus IDs exactos, incluidos los objetos del catálogo complementario.
- Gracias a UltimateScrumMaster por identificar el problema y proponer la solución. [Issue #1](https://github.com/TvDeivi/FrostmourneSims/issues/1)

## v0.1.12 Beta

- El cambio de armas retira y restaura la mano izquierda cuando uno de los equipos deja la ranura vacía. Los cambios de estadísticas se calculan sobre las ranuras que realmente se intercambian.
- Flametongue solo imbuye armas. El glifo deja de aportar crítico con hechizos por una ranura vacía, un escudo o un objeto de mano izquierda que no sea un arma.

## v0.1.11 Beta

- Los tiempos de lanzamiento de Brujo usan la celeridad del arma equipada aunque haya un arma alternativa configurada.
- Magia negra solo puede activarse mientras el arma encantada esté equipada.
- La cadencia estimada de las hogueras y Nube tormentosa de Hodir conserva las fracciones de segundo.
- Se añaden pruebas funcionales de los umbrales de Deathbringer y Darkruned y de sus interacciones con glifos.

## v0.1.10 Beta

- Las simulaciones con semilla fija devuelven las acciones de combate y los recursos en un orden estable.
- El cambio de arma aplica los bonus de ranura y los multiplicadores de equipo. Distingue copias del mismo objeto con gemas o encantamientos distintos.
- Los dos IDs de Armata Strigoi comparten un solo proc. El efecto estimado se activa según el arma equipada al intercambiarla.
- Se amplían las regresiones de Ilustración del Alma de dragón y la comparación entre Simulate, Batch y EP en los tres modos.

## v0.1.9 Beta

- EP muestra los errores de la simulación base y de las variantes de estadísticas, evitando resultados vacíos y fallos del proceso de simulación.
- Los perfiles importados con listas abreviadas de estadísticas adicionales producen los mismos pesos que los perfiles equivalentes completados con ceros.

## v0.1.8 Beta

- Los encuentros por salud terminan al alcanzar el umbral de daño. El DPS y las demás métricas por segundo usan la duración real del combate. Las condiciones de rotación conservan las fracciones de segundo.
- Simulate, Batch y EP avisan si falta la salud del objetivo o su valor es inválido. EP se puede volver a calcular tras corregir el encuentro.

## v0.1.7 Beta

- Fan of Knives lanza Tricks of the Trade con otro jugador de banda como destinatario válido. Sin destinatario válido, el pícaro conserva la energía y el GCD.
- Las consultas APL de disponibilidad conservan el coste del lanzamiento y la espera por maná.
- Una secuencia estricta bloqueada cede el turno a la siguiente prioridad hasta que avance el tiempo de simulación.

## v0.1.6 Beta

- Fan of Knives usa Cold Blood sin Felstriker equipado y espera mientras su proc esté activo.
- Sangre tanque puede encolar Rune Strike sin reservar poder rúnico para Dancing Rune Weapon si falta el talento. Las forjas de runas y los sigilos se registran antes de la primera simulación.
- La APL avanzada de Elemental usa el aura común de Illustration of the Dragon Soul para ambos IDs y exige Fire Elemental disponible antes de iniciar la secuencia de snapshot.
- Las operaciones de duración de las APL evitan que las recargas no disponibles desborden a tiempo negativo.

## v0.1.5 Beta

- Añade el preset de General Vezax de 10 jugadores con estadísticas de referencia de Wrath. Los tiempos, los vapores y el ajuste live siguen pendientes de verificación.
- El descuento de Shadow Crash se aplica tras los modificadores de coste de cada hechizo. Las acumulaciones de Arcane Blast dejan de alterar el descuento y el coste se restaura al salir del charco.
- El selector avanzado distingue IA que comparten ID de NPC. Editar un objetivo deja disponibles los presets originales.

## v0.1.4 Beta

- Firestarter aplica la probabilidad por impacto de cada rango. La APL de Fuego en área conserva la prioridad de Flamestrike instantáneo con el proc activo.
- Las APL de Chamán Elemental invocan el elemental activado aunque falte un proc de abalorio. La secuencia de snapshot mantiene la prioridad inicial.
- Las condiciones APL de auras siguen al objetivo actual cuando solo algunos enemigos tienen el aura. Sigue apareciendo un aviso si ningún objetivo la tiene.
- La importación se cierra correctamente aunque se envíe durante la animación de apertura.

## v0.1.3 Beta

- Batch conserva configuraciones del mismo ID con gemas o encantamientos distintos, compara el equipo puesto con el mismo número de iteraciones y admite bandas con huecos.
- Las condiciones APL del jefe siguen al objetivo actual. La rotación de Escarcha con secundaria Profano comprueba ambas runas antes de Unbreakable Armor. La rotación automática de Profano respeta si el personaje aprendió Scourge Strike.
- El selector vuelve a ofrecer General Vezax y añade Hodir y Algalon de 10 jugadores. Cada tamaño usa sus rangos de hechizos y parte de la temporización y las posiciones sigue estimada.
- Druida Restauración añade Wild Growth y una APL de banda. Los bonus T8 de Sacerdote Sombras tienen regresiones en los tres modos.
- FrostmourneExporter 2.0.3 avisa si no identifica el conjunto racial. El simulador conserva los glifos desconocidos y muestra los avisos después de cerrar el diálogo de importación.
- Sigue pendiente comprobar esta versión del addon dentro del juego y contrastar con registros de combate los efectos y encuentros sin confirmar.
