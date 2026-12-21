# HaxZero I6

Abre HaxBall en una ventana propia de Brave, sin límite de FPS ni VSync, y con controles para fijar el ritmo del juego.

## Qué necesitas

- Windows 10 u 11 de 64 bits.
- [Brave](https://brave.com/download/) instalado en su ruta normal: `C:\Program Files\BraveSoftware\Brave-Browser\Application\brave.exe`. Si lo tienes en otra carpeta, HaxZero no lo encuentra.
- [Visual C++ Redistributable x64](https://aka.ms/vs/17/release/vc_redist.x64.exe), solo si Windows dice que falta `VCRUNTIME140.dll`.

Esta versión está hecha para procesadores Ryzen. En Intel no está probada.

## Cómo usarlo

1. Descarga `HaxZero-I6.exe`: ábrelo en esta página y pulsa el botón de descarga (*Download raw file*).
2. Ábrelo con doble clic. No se instala.
3. El ejecutable no está firmado, así que Windows puede mostrar "Windows protegió su PC". Antes de abrirlo, comprueba el SHA-256 de abajo.

HaxZero usa un perfil de Brave aparte, en `%LOCALAPPDATA%\HaxZero`. Tu nick y tu configuración de HaxBall se ponen de nuevo ahí.

## Teclas

| Tecla | Qué hace |
|---|---|
| `F2` | Cambia el ritmo: 432, 576, 720, 864, 1008 |
| `Shift` + `F2` | Sin límite |
| `F4` | Vuelve a 432 |
| `F8` | Mide la respuesta durante 30 segundos; otra vez para terminar o cerrar |
| `F9` | Muestra las últimas 12 mediciones |

Si el juego se traba, baja solo a 432.

## Atajos de chat

| Escribes | Se completa como |
|---|---|
| `/ext` | `/extrapolation 60` |
| `/hc` o `/hand` | `/handicap 100` |

## Comprobar el archivo

En PowerShell, dentro de la carpeta donde lo descargaste:

```powershell
Get-FileHash .\HaxZero-I6.exe -Algorithm SHA256
```

Debe salir:

```
6D7A28A6810BF6DFE807D69695F43DB5734A4CF0092082F7F29DB8EE56C79694
```

HaxZero no es un proyecto oficial de HaxBall ni de Brave.
