# Piracy Checks

Imported and adapted from the upstream decomp/port documentation.

Perfect Dark contains checks for unusual or modified runtime conditions. In the original N64 game, these checks can corrupt memory, break doors, alter movement, trigger crashes, or create other disruptive behavior.

The decomp project wraps decompiled piracy checks in `#if PIRACYCHECKS`. Normal decomp builds keep checks enabled and update expected checksums during the build.

## Examples

| Check | When It Runs | Example Payload |
|---|---|---|
| `boot` | Power-on before legal screen. | Infinite loop. |
| `doorFinishClose` | When a door finishes closing. | Makes doors impossible to open. |
| `chrsCheckForNoise` | When a guard hears the player. | Can corrupt Skedar King body setup. |
| `lvReset` | When loading a stage. | Can damage save data behavior. |
| `bodyAllocateEyespy` | When loading a stage with the eyespy. | Can break memory freeing for room loading. |
| `chrConsiderGrenadeThrow` | When a chr decides to throw a grenade. | Can surround the player with explosions. |
| `glassDestroy` | When glass breaks. | Can alter audio frequency. |
| `explosionAlertChrs` | During explosions. | Can make explosions huge. |

## Friends of Joanna Notes

Most players should never need to think about these checks. They matter to developers and mod authors when comparing against decomp behavior, building N64-side setup assets, or diagnosing a crash that only appears in a ROM-build workflow.

For the PC port modloader, focus first on `pd.log`, filetable traces, modconfig parsing, and the ImGui debugger before suspecting inherited piracy-check behavior.
