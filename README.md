# SlenderHunter
 
Mod para **Slender: The Arrival** (remaster 2023, Unreal Engine 5.3) que añade un menú de trucos y una pistola para dispararle a Slender.
 
![arma en el nivel Into the Abyss](./primeras_versiones.png)
 
> Proyecto personal sin fines comerciales. No modifica los `.pak` del juego y se desinstala borrando dos elementos.
 
---
 
## Qué hace
 
**Pistola en primera persona**
Se genera en tiempo de ejecución con `ProceduralMeshComponent`. No necesita el editor de Unreal ni archivos `.pak`. Tiene 6 balas, retroceso y recarga. Si le das a Slender, queda aturdido 8 segundos.
 
**Menú (F1)**
 
| Grupo   | Opción              | Efecto                                    |
|---------|---------------------|-------------------------------------------|
| Jugador | Inmortal            | Desactiva el daño recibido (experimental) |
|         | Velocidad           | x1 · x1.5 · x2 · x3                        |
|         | Salto               | x1 · x1.8 · x3                             |
|         | Volar               | Noclip; Q/E para subir y bajar            |
| Arma    | Pistola             | Saca o guarda el arma                     |
|         | Balas infinitas     | Sin recarga                               |
| Mundo   | Congelar a Slender  | Lo detiene por completo                   |
|         | Tiempo              | x0.25 a x2 para todo el juego             |
 
## Controles
 
| Tecla           | Acción                         |
|-----------------|--------------------------------|
| `F1`            | Abrir / cerrar menú            |
| `↑` `↓`         | Moverse por el menú            |
| `Enter` `→` `←` | Cambiar opción                 |
| `Retroceso`     | Cerrar menú                    |
| `F5`            | Sacar / guardar pistola        |
| `Clic izq.`     | Disparar                       |
| `R`             | Recargar                       |
| `Q` / `E`       | Subir / bajar al volar         |
| `F9`            | Recon: vuelca datos del juego a archivo |
 
## Instalación
 
Requiere **UE4SS v4.0.0** (incluido en `ue4ss/UE4SS_v4.0.0.zip`).
 
1. Abre la carpeta del juego:
   `steamapps\common\Slender - The Arrival\SlenderTheArrival\Binaries\Win64\`
2. Descomprime ahí el zip de UE4SS. Deben quedar `dwmapi.dll` y la carpeta `ue4ss\`.
3. Copia `mod\SlenderHunter\` a `ue4ss\Mods\`.
4. Agrega `SlenderHunter : 1` en `ue4ss\Mods\mods.txt`, encima de la línea `Keybinds : 1`.
5. Abre el juego.
**Desinstalar:** borra `dwmapi.dll` y la carpeta `ue4ss\` de `Win64`.
 
## Estructura
 
```
SlenderMod/
├─ mod/SlenderHunter/Scripts/
│  ├─ main.lua          lógica, opciones y teclas
│  ├─ menu.lua          menú dibujado con el HUD del juego
│  ├─ viewmodel.lua     pistola en primera persona y retroceso
│  └─ pistol_mesh.lua   malla de la pistola (generada)
├─ assets/pistol/
│  ├─ gen_simple.py     genera pistol.obj (medidas en cm)
│  └─ tolua.py          convierte pistol.obj a pistol_mesh.lua
├─ ue4ss/               UE4SS v4.0.0 original
├─ docs/                estado del proyecto y capturas
└─ backups/             versiones anteriores que funcionaron
```
 
**Cambiar el modelo del arma:** edita las medidas en `gen_simple.py`, ejecuta `python gen_simple.py` y luego `python tolua.py`. Copia el `pistol_mesh.lua` resultante a `Scripts\`.
 
## Estado
 
| Versión | Estado        | Notas                                                          |
|---------|---------------|----------------------------------------------------------------|
| v0.1.1  | Probada       | La pistola aparece y dispara; material gris por defecto        |
| v0.3    | Sin probar    | Menú F1, detección amplia de Slender, arma simplificada        |
 
**Pendiente**
- Confirmar que el menú se dibuja (depende del HUD del juego; plan B: ImGui en C++).
- Identificar la clase real de Slender con el recon (`F9`).
- Inmortalidad real, quitar la estática y linterna infinita a partir del dump del jugador.
## Créditos
 
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS): inyector y API Lua.
- *Slender: The Arrival* es propiedad de Blue Isle Studios. Este mod no está afiliado al estudio.
 
