## What is this?
This is an API for shader developers, which allows to change how Chunks Fade In injects into Iris shaders. Added in `v2.0.6`, Distant Horizons support added in `v3.0.0`.

<br>

## Implementing support (if it doesn't work as is)
The automatically injected [fragment modifier](#fragment-modifier) for fading can be incorrect. Since `v3.0.0` fading is done by sampling sky (also this sky buffer has DH terrain if it's installed) instead of how it was before - just with the fog color. So, if your sky is rendered not in `gbuffers_skybasic`, it will break.

<a id="skyLod"></a>
The "skyLod" buffer is sampleable via [vec3 cfi_sampleSkyLodTexture()](#vec3-cfi_sampleskylodtexture) in `gbuffers_skybasic`, `gbuffers_skytextured`, `dh_terrain` and `dh_water`, but only if fade is enabled. It's lifecycle is:
- Blits right after MC sky pass – `gbuffers_skybasic` and `gbuffers_skytextured`.
- Usable in `dh_terrain` and `dh_water`, will contain what your sky pass outputted.
- Blits right after DH LOD pass – `dh_terrain` and `dh_water`.
- Usable in `gbuffers_terrain` and `gbuffers_water`, will contain both sky and LODs.

Most useful functions (only for fragment shader):
- [vec3 cfi_applyFade(vec3 fullyUnfaded, vec3 fullyFaded)](#vec3-cfi_applyfadevec3-fullyunfaded-vec3-fullyfaded) - just applies a `mix(fullyUnfaded, fullyFaded, cfi_calculateFade())`.
- [float cfi_calculateFade()](#float-cfi_calculatefade) - returns current fade factor (progress), where 0.0 is fully unfaded and 1.0 is fully faded.
- [bool cfi_dhLodIsMasked()](#bool-cfi_dhlodismasked) - returns true if the LOD pixel is inside a loaded, rendered and fully faded chunk.

The way you implement all of this is not important, but here are some ideas:
- *(if you support DH)* In `dh_terrain` and `dh_water`:
  - Calculate your sky color and fade it with LOD color. Also store the LOD color in a buffer (you can use skyLod buffer).
  - OR
  - Do not fade here, instead fade later in a deferred pass by sampling the fade factor. Just store the LOD color and fade factor (for example as alpha) in a buffer (you can use skyLod buffer).
- In `gbuffers_terrain` and `gbuffers_water`:
  - *(if you support DH)* Sample the LOD color and fade with it. If a LOD has not been drawn, instead fade by calculating sky color.
  - OR
  - *(if you support DH)* Sample the LOD color and fade with it. Then output into a buffer (maybe same as for LODs), writing new color and fade factor.
  - OR
  - *(if you don't support DH)* Calculate your sky color and fade it with the chunk color.
  - OR
  - *(if you don't support DH)* Do not fade here, instead fade later in a deferred pass by sampling the fade factor. Just store the color and fade factor (for example as alpha) in a buffer.

<br>

## Usable defines
Place these `#define ...` somewhere in your shader source. **They affect only a single program.**

#### `CHUNKS_FADE_IN_FORCE_DEFINES`
Forces the injection of [config defines](#injected-defines) in any program.

#### `CHUNKS_FADE_IN_NO_MOD_INJECT`
Disables:
- [Vert init modifier](#vert-init-modifier)
- [Fragment modifier](#fragment-modifier)

#### `CHUNKS_FADE_IN_NO_FRAG_MOD_INJECT`
Disables:
- [Fragment modifier](#fragment-modifier)

#### `CHUNKS_FADE_IN_NO_VERT_MOD_INJECT`
Disables:
- [Vert init modifier](#vert-init-modifier)

#### `CHUNKS_FADE_IN_NO_CURVATURE`
Disables:
- Curvature in [vert init modifier](#vert-init-modifier)

#### `CHUNKS_FADE_IN_NO_INJECT`
Leaves **ONLY**:
- [Vertex in](#vertex-in)
- [cfi_calculateCurvature](#vec3-cfi_calculateCurvature)
- [cfi_calculateCurvature](#vec3-cfi_calculateCurvaturevec3-globalPos)
- [cfi_calculateDisplacement](#vec3-cfi_calculateDisplacement)
- [cfi_calculateDisplacement](#vec3-cfi_calculateDisplacementvec3-localPos)
- [cfi_getFadeData](#vec4-cfi_getFadeData)

<br>

## Injected defines
These are injected always, only into **shadow, gbuffers_terrain and gbuffers_water programs, unless forced by `CHUNKS_FADE_IN_FORCE_DEFINES`**.
```glsl
#define CHUNKS_FADE_IN_ENABLED

// if fade enabled:
#define CFI_FADE_FULL 0
#define CFI_FADE_LINED 1
#define CFI_FADE_BLOCK 2
#define CFI_FADE_VERTEX 3
// "Fade type"
#define CFI_FADE /* ordinal from above */

// if animation enabled:
#define CFI_ANIMATION_FULL 0
#define CFI_ANIMATION_SCALE 1
#define CFI_ANIMATION_JAGGED 2
#define CFI_ANIMATION_DISPLACEMENT 3
// "Animation type"
#define CFI_ANIMATION /* ordinal from above */

// if curvature enabled:
#define CFI_CURVATURE /* [-65536; 65536] */
```

<br>

## API functions
They are injected **only in gbuffers_terrain, gbuffers_water, shadow, dh_terrain, dh_water and dh_shadow** programs.

### Vertex
#### **DH ONLY** `void cfi_initOutVars()` [🔗](https://github.com/kerudion/chunksfadein/blob/634cc693ec801dba5cb818b55b4d1181e9885ca4/common/src/main/java/com/koteinik/chunksfadein/core/FadeShader.java#L483-L491)
Initializes all of the internal out variables with default localPos and worldPos.

#### **DH ONLY** `void cfi_initOutVars(vec3 localPos, vec3 worldPos)` [🔗](https://github.com/kerudion/chunksfadein/blob/634cc693ec801dba5cb818b55b4d1181e9885ca4/common/src/main/java/com/koteinik/chunksfadein/core/FadeShader.java#L494-L506)
`localPos` - position of the vertex in the LOD mesh.
`worldPos` - position of the vertex in the world, where (0, 0, 0) is the camera.

Initializes all of the internal out variables.

#### `vec3 cfi_calculateDisplacement()` [🔗](https://github.com/kerudion/chunksfadein/blob/634cc693ec801dba5cb818b55b4d1181e9885ca4/common/src/main/java/com/koteinik/chunksfadein/core/FadeShader.java#L178-L186)
Calculates displacement (see [`cfi_calculateDisplacement(vec3 localPos)`](#vec3-cfi_calculatedisplacementvec3-localpos) below) with the default local position provided by Sodium.

Example:
```glsl
gl_Position += cfi_calculateDisplacement();
```

#### `vec3 cfi_calculateDisplacement(vec3 localPos)` [🔗](https://github.com/kerudion/chunksfadein/blob/634cc693ec801dba5cb818b55b4d1181e9885ca4/common/src/main/java/com/koteinik/chunksfadein/core/FadeShader.java#L196-L221)
Calculates displacement. `localPos` must be a local position in the chunk. `localPos` is used by "DISPLACEMENT" (for calculating a random seed) and by "SCALE" (for scaling) animation types.

Example:
```glsl
gl_Position += cfi_calculateDisplacement(gl_Vertex);
```

#### `vec3 cfi_calculateCurvature()` [🔗](https://github.com/kerudion/chunksfadein/blob/634cc693ec801dba5cb818b55b4d1181e9885ca4/common/src/main/java/com/koteinik/chunksfadein/core/FadeShader.java#L135-L143)
Calculates displacement (see [`cfi_calculateCurvature(vec3 globalPos)`](#vec3-cfi_calculatecurvaturevec3-globalpos) below) with the default global position provided by Sodium.

Example:
```glsl
gl_Position += cfi_calculateCurvature();
```

#### `vec3 cfi_calculateCurvature(vec3 globalPos)` [🔗](https://github.com/kerudion/chunksfadein/blob/634cc693ec801dba5cb818b55b4d1181e9885ca4/common/src/main/java/com/koteinik/chunksfadein/core/FadeShader.java#L154-L168)
Calculates world curvature. `globalPos` must be the position relative to the camera.

Example:
```glsl
gl_Position += cfi_calculateCurvature(gl_Position);
```

#### `vec4 cfi_getFadeData()` [🔗](httpshttps://github.com/kerudion/chunksfadein/blob/634cc693ec801dba5cb818b55b4d1181e9885ca4/common/src/main/java/com/koteinik/chunksfadein/core/FadeShader.java#L230-L238)
Returns the current offset (x, y, z) and fade factor (w, 0.0 is unfaded, 1.0 is fully faded).

Example:
```glsl
gl_Position += cfi_getFadeData().xyz;
```

<br>

### Fragment
#### **DH ONLY** `bool cfi_dhLodIsMasked()` [🔗](https://github.com/kerudion/chunksfadein/blob/634cc693ec801dba5cb818b55b4d1181e9885ca4/common/src/main/java/com/koteinik/chunksfadein/core/FadeShader.java#L417-L425)
Returns true if the the current LOD pixel is in a chunk that is built, rendered and fully faded. Uses default local and worls positions.

Example:
```glsl
if (cfi_dhLodIsMasked()) {
    discard;
}
```

#### **DH ONLY** `bool cfi_dhLodIsMasked(vec3 localPos, vec3 worldPos)` [🔗](https://github.com/kerudion/chunksfadein/blob/634cc693ec801dba5cb818b55b4d1181e9885ca4/common/src/main/java/com/koteinik/chunksfadein/core/FadeShader.java#L428-L440)
`localPos` - position of the vertex in the LOD mesh.
`worldPos` - position of the vertex in the world, where (0, 0, 0) is the camera.

Returns true if the the current LOD pixel is in a chunk that is built, rendered and fully faded.

Example:
```glsl
if (cfi_dhLodIsMasked(gl_Position, gl_Vertex)) {
    discard;
}
```

#### `vec3 cfi_applySkyLodFade(vec3 fullyFaded)` [🔗](https://github.com/kerudion/chunksfadein/blob/634cc693ec801dba5cb818b55b4d1181e9885ca4/common/src/main/java/com/koteinik/chunksfadein/core/FadeShader.java#L39-L53)
Mixes sky color (and/or DH LOD color) ([read more here](#implementing-support-if-it-doesnt-work-as-is)) with `fullyFaded` based on `cfi_applyFade()`.

Example:
```glsl
gl_FragData[0].rgb = cfi_applySkyLodFade(gl_FragData[0].rgb);
```

#### `vec3 cfi_applyFogFade(vec3 fullyFaded)` [🔗](https://github.com/kerudion/chunksfadein/blob/634cc693ec801dba5cb818b55b4d1181e9885ca4/common/src/main/java/com/koteinik/chunksfadein/core/FadeShader.java#L62-L76)
Mixes fog color with `fullyFaded` based on `cfi_applyFade()`. This is an outdated method to do fading, please fade with sky with [cfi_applySkyLodFade](#vec3-cfi_applyskylodfadevec3-fullyfaded).

Example:
```glsl
gl_FragData[0].rgb = cfi_applyFogFade(gl_FragData[0].rgb);
```

#### `vec3 cfi_applyFade(vec3 fullyUnfaded, vec3 fullyFaded)` [🔗](https://github.com/kerudion/chunksfadein/blob/634cc693ec801dba5cb818b55b4d1181e9885ca4/common/src/main/java/com/koteinik/chunksfadein/core/FadeShader.java#L85-L99)
Mixes `fullyUnfaded` and `fullyFaded` based on `cfi_calculateFade()`.

Example:
```glsl
gl_FragData[0].rgb = cfi_applyFade(vec3(1.0), gl_FragData[0].rgb);
```

#### `float cfi_calculateFade()` [🔗](https://github.com/kerudion/chunksfadein/blob/634cc693ec801dba5cb818b55b4d1181e9885ca4/common/src/main/java/com/koteinik/chunksfadein/core/FadeShader.java#L108-L125)

Calculates current fade, including all the different fading types.

Example:
```glsl
gl_FragData[0].rgb = mix(vec3(1.0), gl_FragData[0].rgb, cfi_calculateFade());
```

#### `vec3 cfi_sampleSkyLodTexture()` [🔗](https://github.com/kerudion/chunksfadein/blob/634cc693ec801dba5cb818b55b4d1181e9885ca4/common/src/main/java/com/koteinik/chunksfadein/core/FadeShader.java#L21-L30)
Samples the [skyLod buffer](#skyLod).

<br>

## Injected variables
### Vertex in
```glsl
struct cfi_ChunkFadeData { vec4 fadeData; };
layout(std140) uniform cfi_ubo_ChunkFadeDatas { cfi_ChunkFadeData cfi_ChunkFadeDatas[256]; };
```
The `cfi_ChunkFadeDatas` is indexed by the `_draw_id` (index of the current Sodium render section inside of a render region, which is a 8x4x8 area of chunks).

### Vertex out
```glsl
#ifndef CHUNKS_FADE_IN_NO_INJECT
flat out float cfi_FadeFactor;

#if CFI_FADE == CFI_FADE_BLOCK
out vec3 cfi_BlockSeed;
#endif

#if CFI_FADE == CFI_FADE_LINED
out float cfi_RefFactor;
#endif

#if CFI_FADE == CFI_FADE_VERTEX
flat out float cfi_RefFactor;
#endif
#endif
```

### Fragment in
```glsl
#ifndef CHUNKS_FADE_IN_NO_INJECT
flat in float cfi_FadeFactor;

#if CFI_FADE == CFI_FADE_BLOCK
in vec3 cfi_BlockSeed;
#endif

#if CFI_FADE == CFI_FADE_LINED
in float cfi_RefFactor;
#endif

#if CFI_FADE == CFI_FADE_VERTEX
flat in float cfi_RefFactor;
#endif
#endif
```

<br>

## Injected code
You can see their source directly in [FadeShader.java](https://github.com/kerudion/chunksfadein/blob/634cc693ec801dba5cb818b55b4d1181e9885ca4/common/src/main/java/com/koteinik/chunksfadein/core/FadeShader.java).

### Vertex
#### Out vars initializer [🔗](https://github.com/kerudion/chunksfadein/blob/634cc693ec801dba5cb818b55b4d1181e9885ca4/common/src/main/java/com/koteinik/chunksfadein/core/FadeShader.java#L283-L291)
This piece of code initializes output variables.

#### Vert init modifier [🔗](https://github.com/kerudion/chunksfadein/blob/634cc693ec801dba5cb818b55b4d1181e9885ca4/common/src/main/java/com/koteinik/chunksfadein/core/FadeShader.java#L317-L333)
This piece of code applies displacement and curvature.

#### Fragment modifier [🔗](https://github.com/kerudion/chunksfadein/blob/634cc693ec801dba5cb818b55b4d1181e9885ca4/common/src/main/java/com/koteinik/chunksfadein/core/FadeShader.java#L335-L337)
This piece of code takes the first output color, and adds fading with sky only if it's `vec3` or `float` (in shadows).