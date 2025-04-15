## What is it for?
This is an API for shader developers, which allows to change how Chunks Fade In injects into Iris shaders. Added in `v2.0.6`.

<br>

## The most common use case
If your shader is complex, the automatically injected [fragment modifier](#fragment-modifier) for fading can be incorrect. To fix this, you need to add the following (for example, for Photon shaders):
```glsl
void main() {
    // ...

    // Disables automatic injection of the "fragment modifier"
#define CHUNKS_FADE_IN_NO_FRAG_MOD_INJECT
    // Defined when fade is enabled and only if in supported programs (shadow, gbuffers_terrain, gbuffers_water)
#ifdef CFI_FADE
    // Uses default fog color and mixes it based on fade progress
    base_color.rgb = cfi_applyFogFade(base_color.rgb);
    // If you have a better color (for example, the sky color) that will make the fading more seamless, you can use it like so:
    // base_color.rgb = cfi_applyFade(myColor, base_color.rgb);
#endif

    // ... (packing logic)
}
```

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
They are injected **only in shadow, gbuffers_terrain and gbuffers_water** programs if the source code contains `"cfi_"`.

### Vertex
#### `vec3 cfi_calculateDisplacement()`
Calculates displacement (see [`cfi_calculateDisplacement(vec3 localPos)`](#vec3-cfi_calculateDisplacementvec3-localPos) below) with the default local position provided by Sodium.

Example:
```glsl
void main() {
    gl_Position += cfi_calculateDisplacement();
}
```

<details>
<summary>Source</summary>

```glsl
vec3 cfi_calculateDisplacement() {
    return cfi_calculateDisplacement(_vert_position);
}
```
</details>

#### `vec3 cfi_calculateDisplacement(vec3 localPos)`
Calculates displacement. `localPos` must be a local position in the chunk. `localPos` is used by "DISPLACEMENT" (for calculating a random seed) and by "SCALE" (for scaling) animation types.

Example:
```glsl
void main() {
    gl_Position += cfi_calculateDisplacement(localPos);
}
```

<details>
<summary>Source</summary>

```glsl
vec3 cfi_calculateDisplacement(vec3 localPos) {
#ifdef CFI_ANIMATION
    vec3 originalPos = localPos;
    localPos = vec3(localPos);
    vec4 chunkFadeData = cfi_getFadeData();

#if CFI_ANIMATION == CFI_ANIMATION_JAGGED || CFI_ANIMATION == CFI_ANIMATION_DISPLACEMENT
    float rand = fract(sin(dot(localPos + vec3(_draw_id), vec3(12.9898, 78.233, 132.383))) * 43758.5453);
    if (rand == 0.0) rand = 0.001;
#endif

#if CFI_ANIMATION == CFI_ANIMATION_FULL
    localPos += chunkFadeData.xyz;
#elif CFI_ANIMATION == CFI_ANIMATION_JAGGED
    localPos += chunkFadeData.xyz * rand;
#elif CFI_ANIMATION == CFI_ANIMATION_DISPLACEMENT
    if (localPos.x != 0.0 && localPos.y != 0.0 && localPos.z != 0.0 && localPos.x != 16.0 && localPos.y != 16.0 && localPos.z != 16.0) {
        float rand2 = fract(sin(dot(localPos - vec3(_draw_id), vec3(12.9898, 78.233, 132.383))) * 43758.5453);
        if (rand2 == 0.0) rand2 = 0.001;
        float rand3 = fract(sin(dot(localPos + vec3(_draw_id * uint(2)), vec3(12.9898, 78.233, 132.383))) * 43758.5453);
        if (rand3 == 0.0) rand3 = 0.001;

        localPos += vec3(rand - 0.5, rand2 - 0.5, rand3 - 0.5) * vec3(chunkFadeData.y);
    }
#elif CFI_ANIMATION == CFI_ANIMATION_SCALE
    localPos = mix(vec3(8.0), localPos, 1.0 - chunkFadeData.y);
#endif

    return localPos - originalPos;
#else
    return vec3(0.0);
#endif
}
```
</details>

#### `vec3 cfi_calculateCurvature()`
Calculates displacement (see [`cfi_calculateCurvature(vec3 globalPos)`](#vec3-cfi_calculateCurvaturevec3-globalPos) below) with the default global position provided by Sodium.

Example:
```glsl
void main() {
    gl_Position += cfi_calculateCurvature();
}
```

<details>
<summary>Source</summary>

```glsl
vec3 cfi_calculateCurvature() {
    return cfi_calculateCurvature(getVertexPosition().xyz);
}
```
</details>

#### `vec3 cfi_calculateCurvature(vec3 globalPos)`
Calculates world curvature. `globalPos` must be the position relative to the camera.

Example:
```glsl
void main() {
    gl_Position = ftransform();
    gl_Position += cfi_calculateCurvature(gl_Position);
}
```

<details>
<summary>Source</summary>

```glsl
vec3 cfi_calculateCurvature(vec3 globalPos) {
#ifdef CFI_CURVATURE
    return vec3(0.0, -dot(globalPos, globalPos) / CFI_CURVATURE, 0.0);
#else
    return vec3(0.0);
#endif
}
```
</details>

#### `vec4 cfi_getFadeData()`
Returns the current offset (x, y, z) and fade factor (w, 0.0 is unfaded, 1.0 is fully faded).

Example:
```glsl
void main() {
    gl_Position += cfi_getFadeData().xyz;
}
```

<details>
<summary>Source</summary>

```glsl
vec4 cfi_getFadeData() {
    return cfi_ChunkFadeDatas[_draw_id].fadeData;
}
```
</details>


### Fragment
#### `vec3 cfi_applyFogFade(vec3 fullyFaded)`
Mixes fog color with `fullyFaded` based on `cfi_applyFade()`.

Example:
```glsl
void main() {
    gl_FragData[0].rgb = cfi_applyFogFade(gl_FragData[0].rgb);
}
```

<details>
<summary>Source</summary>

```glsl
vec3 cfi_applyFogFade(vec3 fullyFaded) {
#ifdef CFI_FADE
    return cfi_applyFade(iris_FogColor.rgb, fullyFaded);
#else
    return vec3(fullyFaded);
#endif
}
```
</details>

#### `vec3 cfi_applyFade(vec3 fullyUnfaded, vec3 fullyFaded)`
Mixes `fullyUnfaded` and `fullyFaded` based on `cfi_calculateFade()`.

Example:
```glsl
void main() {
    gl_FragData[0].rgb = cfi_applyFade(vec3(1.0), gl_FragData[0].rgb);
}
```

<details>
<summary>Source</summary>

```glsl
vec3 cfi_applyFade(vec3 fullyUnfaded, vec3 fullyFaded) {
#ifdef CFI_FADE
    return mix(fullyUnfaded, fullyFaded, cfi_calculateFade());
#else
    return vec3(fullyFaded);
#endif
}
```
</details>

#### `float cfi_calculateFade()`
Calculates current fade, including all the different fading types.

Example:
```glsl
void main() {
    gl_FragData[0].rgb = mix(vec3(1.0), gl_FragData[0].rgb, cfi_calculateFade());
}
```

<details>
<summary>Source</summary>

```glsl
float cfi_calculateFade() {
#ifdef CFI_FADE
    float fade = 0.0;

#if CFI_FADE == CFI_FADE_FULL
    fade = cfi_FadeFactor;
#endif
#if CFI_FADE == CFI_FADE_LINED
    fade = cfi_RefFactor <= cfi_FadeFactor ? 1.0 : 0.0;
#endif
#if CFI_FADE == CFI_FADE_BLOCK
    float rand = fract(sin(dot(floor(cfi_BlockSeed), vec3(12.9898, 78.233, 132.383))) * 43758.5453);
    if (rand == 0.0) rand = 0.001;

    fade = cfi_FadeFactor > rand ? 1.0 : cfi_FadeFactor / rand;
#endif
#if CFI_FADE == CFI_FADE_VERTEX
    fade = cfi_RefFactor;
#endif

    return fade;
#else
    return 1.0;
#endif
}
```
</details>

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
*Macros and API are used for illustration purposes.*

You can see their source directly in [FadeShader.java](https://github.com/kerudion/chunksfadein/blob/1.21.4/common/src/main/java/com/koteinik/chunksfadein/core/FadeShader.java).

### Vertex
#### Out vars initializer
```glsl
// _vert_init is a function added by Sodium
void _vert_init() {
    // ...

#if defined(CHUNKS_FADE_IN_ENABLED) && !defined(CHUNKS_FADE_IN_NO_INJECT)
    vec3 position = getVertexPosition().xyz;

#if defined(CFI_ANIMATION) || defined(CFI_FADE)
    vec4 chunkFadeData = cfi_ChunkFadeDatas[_draw_id].fadeData;
#if CFI_ANIMATION == CFI_ANIMATION_JAGGED || CFI_ANIMATION == CFI_ANIMATION_DISPLACEMENT || CFI_FADE == CFI_FADE_VERTEX
    float rand = fract(sin(dot(_vert_position + vec3(_draw_id), vec3(12.9898, 78.233, 132.383))) * 43758.5453);
    if (rand == 0.0) rand = 0.001;
#endif
#endif

#ifdef CFI_FADE
    cfi_FadeFactor = chunkFadeData.w;
#if CFI_FADE == CFI_FADE_BLOCK
    cfi_BlockSeed = _vert_position + vec3(_draw_id);
#endif
#if CFI_FADE == CFI_FADE_VERTEX
    cfi_RefFactor = cfi_FadeFactor > rand ? 1.0 : cfi_FadeFactor / rand;
#endif
#if CFI_FADE == CFI_FADE_LINED
    cfi_RefFactor = _vert_position.y / 16.0;
#endif
#endif
#endif
}
```

#### Vert init modifier
```glsl
// _vert_init is a function added by Sodium
void _vert_init() {
    // ... (here goes the "out vars initializer")

#if defined(CHUNKS_FADE_IN_ENABLED) && !defined(CHUNKS_FADE_IN_NO_INJECT) && !defined(CHUNKS_FADE_IN_NO_VERT_MOD_INJECT) && !defined(CHUNKS_FADE_IN_NO_MOD_INJECT)
    _vert_position += cfi_calculateDisplacement(_vert_position);

#if defined(CFI_CURVATURE) &&!defined(CHUNKS_FADE_IN_NO_CURVATURE)
    _vert_position += cfi_calculateCurvature(position);
#endif
#endif
}
```

#### Fragment modifier
```glsl
layout (location = 0) out vec4 outColor; // takes the name of the first out color

void main() {
    // ...

    outColor.rgb = cfi_applyFogFade(outColor.rgb);
}
```