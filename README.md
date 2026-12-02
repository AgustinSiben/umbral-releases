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
