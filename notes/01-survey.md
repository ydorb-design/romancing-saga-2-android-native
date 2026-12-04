# 01: Survey and provisional profile (2026-12-04)

Base game plus update v196608 (1.1.0), merged into one `.nup` with `nximport_cli`. Base and update are the same release (`010045301B86C000`), Switch 1.

## What the survey found

- Unreal Engine 4.27.2, NintendoSDK 16.2.6.
- NVN. Shaders are stored in the game files: `shader_split.py` read 26,811 of them. The first split stopped until the shader archives were unpacked; after that it ran clean.
- Every shader converted and passed `spirv-val`. Pack size 329 MB.
- No `[RED]` lines apart from the standard warning that the memory values are guesses.

## Memory

The survey's guess was a 64 GB region meant for a Mac. Took Dragon Quest III HD-2D's layout instead, which uses the same Unreal Engine version and SDK build:

```
mem_reserve    0xF0000000
mem_alias      0xC8000000
mem_stack      0x10000000
app_pool       0xCD500000
sys_resource   0x6400000
```

`sys_resource` is the 100 MB the game itself asks for. These worked for 10 minutes on Turnip (alias region mapped peaked at +1.25 GB of 3.12 GB on the System run); not tuned further.

## Frame rate

No frame-rate key. The game ran at 60 fps on the Thor and game speed felt normal, but nothing was measured with a timer, so no cap is offered.
