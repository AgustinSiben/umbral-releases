# Umbral: descargas

Juego de terror asimétrico para PC (Windows): **1 fantasma contra hasta 4
investigadores**. Los investigadores juntan evidencias y tienen que nombrar
al fantasma en un ritual; el fantasma quiere atraparlos antes.

> Este repositorio solo tiene las versiones para descargar. El código del
> juego no está acá.

## Descargar

1. Entrá a **[Releases](../../releases/latest)** y bajá el `.zip` de la última versión.
2. Descomprimilo y abrí `Umbral.exe`.
3. Si Windows dice "Windows protegió su PC": tocá **Más información** →
   **Ejecutar de todas formas** (el juego todavía no está firmado).

Adentro del zip está `COMO_JUGAR.txt` con todos los controles y las reglas.

## Cómo jugar con amigos

1. Uno toca **Crear sala**. La primera vez Windows pregunta por el
   firewall: tocá **Permitir**. En la sala aparece la IP para compartir.
2. Los demás tocan **Unirse a una sala**, escriben esa IP y **Conectar**.
3. Quien creó la sala toca **Empezar partida**.

Todos tienen que tener **la misma versión**. Para jugar por internet,
quien crea la sala abre el puerto **7777 UDP** en su router (el juego
intenta hacerlo solo). Si no se puede, sirve una VPN para juegos (Radmin
VPN, ZeroTier o Tailscale).

## Reportar problemas

Si algo falla o se traba, mandale a Agustin una captura y estos archivos:

- **Registro del juego:** `%APPDATA%\Godot\app_userdata\Umbral\logs\godot.log`
  (el último; los anteriores tienen la fecha en el nombre).
- **Grabación de la partida** (solo en la PC de quien creó la sala):
  `%APPDATA%\Godot\app_userdata\Umbral\partidas\`

Para abrir la carpeta, pegá la dirección en la barra del Explorador de
archivos (o en Win + R) y apretá Enter. Contá también qué estabas haciendo,
en qué minuto de la partida y qué versión tenés (aparece en el menú).
## Estado

Versión alpha: cosas por ajustar. Si encontrás un error o algo se siente
injusto, avisale a Agustin.

## Créditos

Hecho con [Godot Engine](https://godotengine.org) (licencia MIT). Los
créditos completos y las licencias están dentro del juego (Menú → Créditos).

<!-- PISTAS:INICIO -->
## Pistas para identificar a cada fantasma

Guía para los investigadores. Hay **6 fantasmas**; cada uno tiene 3 evidencias
(una combinación única), una forma de cazar, una debilidad y una **ulti**
sutil que lo delata si alguien presta atención.

### Cómo aparecen las evidencias

- El fantasma deja un **Rastro** cada vez que usa un poder (desde el nivel 2;
  su ulti siempre deja uno, más fuerte). Cada Rastro es **una de sus 3
  evidencias** y dura 45 s en ese lugar.
- Su **sala ancla** suelta evidencia sola cada tanto. Esa sala **se siente
  helada** (lo avisa la pantalla).
- Las evidencias también se leen **muy cerca del fantasma mismo** (unos 2,5 m).
- Los ítems leen un Rastro a unos 4 m (al doble si el fantasma está en nivel 3).

### Las 6 evidencias

Las evidencias son **lo que ves** con cada ítem. No se guardan ni se entregan:
las sabés porque las viste. Si querés, anotalas en el **diario** (Tab), que
filtra los fantasmas posibles; es opcional y sirve para **descartar**.

| Evidencia | Ítem | Qué se ve |
|---|---|---|
| **Ceniza** | Lámpara de sodio | Con la lámpara prendida aparecen huellas de ceniza naranjas |
| **Placa** | Cámara de placas (4 fotos) | En la foto aparece una silueta |
| **Escarcha** | Espejo de bolsillo | El espejo se empaña con la forma de una mano |
| **Brújula** | Brújula de latón | La aguja gira sin control |
| **Diapasón** | Diapasón | Al golpearlo (click), sigue vibrando solo |
| **Humo** | Varillas de incienso | Al clavarlo arde 5 s: si el fantasma tiene Humo, el humo se le pega y lo sigue 10 s; también se desvía si hay un Rastro de Humo cerca |

### Los 6 fantasmas

### Titiritero
- **Evidencias:** Ceniza, Brújula, Placa.
- **Inspiración:** el espíritu guardián de la casa eslavo, que cuando se ofende
  esconde y cambia las cosas de lugar.
- **Ulti, "Fuera de lugar":** mueve en silencio hasta 3 trampas o ítems del
  piso a otras puertas o salas.
- **Seña:** "yo dejé la campana en la cocina y ahora está en el baño".
- **Cómo caza:** las puertas que traba siguen trabadas.

### Murmullo
- **Evidencias:** Diapasón, Escarcha, Humo.
- **Inspiración:** los espíritus del eco de las montañas, que devuelven la voz.
- **Ulti, "Eco":** con 2 o más investigadores vivos, repite 2 s de la voz de
  uno de ellos en otra habitación.
- **Seña:** "te escuché en el living, pero vos estabas conmigo".
- **Cómo caza:** sin ruido de pasos.

### Luz Mala
- **Evidencias:** Ceniza, Escarcha, Placa (las tres son físicas).
- **Inspiración:** la luz que se ve de noche a lo lejos en el campo y se aleja
  si la seguís.
- **Ulti, "Farol lejano":** solo el investigador más alejado del grupo ve una
  luz tenue a lo lejos; si la sigue, se aleja y lo lleva hacia lo oscuro.
  Mirarla le baja el Nervio.
- **Seña:** "¿ustedes ven esa luz?", y nadie más la ve.
- **Cómo caza:** se ve un resplandor donde está. Con la Interferencia, la
  radio pasa una **milonga** (los demás fantasmas, un **tango**).
- **Debilidad:** la linterna apuntándole de frente la frena.

### Llorona
- **Evidencias:** Escarcha, Humo, Brújula.
- **Inspiración:** la mujer que llora a sus hijos cerca del agua, un alma en
  pena de las leyendas latinoamericanas.
- **Ulti, "El llanto":** el investigador más solo (nadie a 8 m) oye un llanto
  bajito que viene de una sala con agua (baño, cocina o lavadero). Si entra
  ahí, la Llorona puede cazarlo aunque su Nervio no esté bajo 50.
- **Seña:** "escuché llorar en el baño", y siempre es una sala con agua.
- **Cómo caza:** en vez de pasos, se oye un llanto.
- **Debilidad:** una vela prendida en la sala la frena.

### Espantapájaros
- **Evidencias:** Ceniza, Humo, Diapasón.
- **Inspiración:** el espantapájaros que cuida el campo y, según cuentos de
  muchos lugares, se mueve cuando nadie lo mira.
- **Ulti, "Quieto":** deja una figura en la sala durante 30 s. Mientras alguien
  la mira, el fantasma no puede moverse; si nadie la mira, va el doble de rápido.
- **Seña:** "esa figura antes no estaba ahí".
- **Cómo caza:** sus pasos suenan a paja.
- **Debilidad:** la lámpara de sodio lo frena el doble.

### Hombre del Gancho
- **Evidencias:** Brújula, Placa, Diapasón.
- **Inspiración:** el hombre del gancho de las leyendas urbanas, que rasguña
  las puertas de noche.
- **Ulti, "Rasguño":** rasguña una puerta cerrada; quien la abra en los 20 s
  siguientes queda marcado (más lento, oye latidos y el fantasma lo ve en la
  cacería).
- **Seña:** rasguños en la puerta que solo se ven de cerca con la linterna.
- **Cómo caza:** se oye un metal raspando.
- **Debilidad:** la bengala lo aturde el doble de tiempo.

### Cómo distinguirlos rápido

| | Ceniza | Placa | Escarcha | Brújula | Diapasón | Humo |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Titiritero | ✓ | ✓ | | ✓ | | |
| Murmullo | | | ✓ | | ✓ | ✓ |
| Luz Mala | ✓ | ✓ | ✓ | | | |
| Llorona | | | ✓ | ✓ | | ✓ |
| Espantapájaros | ✓ | | | | ✓ | ✓ |
| Hombre del Gancho | | ✓ | | ✓ | ✓ | |

- Con **2 evidencias** casi siempre quedan 1 o 2 opciones; la ulti y la forma
  de cazar terminan de decidir.
- **Radio con milonga:** Luz Mala, sin dudas.

### El ritual

Hay que llevar al altar los **3 objetos del ritual** (vela, sal y campanita,
repartidos por la casa) y nombrar al fantasma con 2 investigadores vivos junto
al altar durante 10 s. Se puede nombrar a **cualquier** fantasma, aunque no
hayan visto ninguna pista. Hay **un solo intento**.

Puntaje al acertar: 100, más 10 por cada minuto que falte para la Medianoche y
25 por cada investigador vivo.

### Ecos (los que murieron)

Los Ecos no pueden hablar normal ni nombrar al fantasma, pero ayudan:
- **Recuerdos:** luces que solo ven los Ecos. Mantener E 4 s quieto al lado
  para sintonizarlo y llevarlo al altar. Si el fantasma atraviesa al Eco
  mientras sintoniza o lo lleva, lo pierde y queda disperso 15 s.
  Con **2 recuerdos** el fantasma se manifiesta un instante y suena una
  campana donde está; con **4**, durante 30 s va dejando sus evidencias a su
  paso.
- **Señales:** 1 susurro grabado (1,5 s de voz por la radio del vivo más
  cercano), 2 huella helada en una pared, 3 mover una taza o un libro,
  4 vela, 5 aferrarse al fantasma. En el diario pueden dejar una Corazonada.
<!-- PISTAS:FIN -->
