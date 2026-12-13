# Better Third Person

Free-orbit third person for Minecraft Bedrock, toggled with an on-screen button (or a keybind): the camera turns
independently, movement is relative to the camera, and your character turns to face the direction you move.
Use it in third person; switch it off for first person.

Built on the FreeLook source by NexCaise (CPNC-1.0, see `files/LICENSE`). Unofficial derivative work, not affiliated
with FreeLook's author or the Java "Better Third Person" mod (only its publicly described behaviour was used).
Personal / non-commercial use only. Do not sell it.

Supported game builds: 1.26.66.x and 1.26.70.x (signatures checked against both libminecraftpe.so files).

## Engines
- **Snapshot engine (default)**: the player's rotation and head rotation are remembered while free look is active
  and written back after the game tried to change them (look input and the camera -> player copy). The camera keeps
  turning. It hooks the same three game functions as other FreeLook mods (look input, camera update, perspective) and
  no longer hooks actor ticks, which keeps it out of the way of other mods. The technique and three function
  signatures (perspective, ClientInstance update, getLocalPlayer) come from Bedrock Tools by RadiantByte; the code here
  is written separately.
- **Classic engine** (menu toggle "Classic FreeLook engine"): the original head lock on actor ticks. Used automatically
  if the look-input or scheme hook cannot be installed.

## Camera-relative movement
The game's own `CameraInputTransformSystem` function is hooked. While free look is active the control-scheme byte is
forced to `1` (camera relative) for that call and restored after, so movement follows the camera and the player turns
toward the movement direction. Menu toggle "Camera-relative movement" (default on); off gives plain FreeLook.

## Mod Menu
- Use Custom Button, keybind (F6 default), **Custom Button Opacity (%) slider**.
- Camera-relative movement, Classic engine, Auto mode, Yield to other FreeLook mods (experimental).

## Auto mode (optional, default off)
- Slow camera movement: the head follows the crosshair like vanilla. A fast flick switches to FreeLook; a sustained
  slow movement switches back. Idle keeps the current mode. Camera speed comes from the look-input hook; the first mode
  switches are logged with the measured speed so the threshold slider can be tuned.

## Compatibility
All hooks go through the launcher's shared hook chain at the lowest priority. "Yield to other FreeLook mods" is an
experimental option that steps aside when the camera update stops reaching this mod.

## Fallbacks
Optional hooks (perspective, ClientInstance, scheme, look input) never stop the mod from loading; failures are logged.
Perspective and ClientInstance fall back to the old RTTI vtable lookup on builds that still have it.

## Not implemented yet
- Attack / place / use direction does not follow the crosshair like the Java mod.
- No automatic first/third person detection.

## Build
GitHub Actions (xmake + NDK r29): pushing to `import/better-third-person` builds `BetterThirdPerson.levipack`.
