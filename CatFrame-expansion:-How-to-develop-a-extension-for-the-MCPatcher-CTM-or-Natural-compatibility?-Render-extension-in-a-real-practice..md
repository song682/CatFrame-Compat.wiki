Status: living document, written against the CatFrame 0.9.4 API surface (the version that introduced `uvOverride`)    
Audience: mod authors who want to change how CatFrame's VMM pipeline renders quads — and future maintainers of CatFrameCompat's bridges    
Case studies: `RPNaturalExtension` (RPMCP Natural Textures → `uvOverride`), `RPCTMRenderExtension` / `CTMRenderExtension` (CTM → `iconOverride`)
Sources of truth: [CatFrame v0.9.4](https://github.com/song682/CatFrame/releases/tag/v0.9.4), [Right-Proper-MCPatcher](https://github.com/vfx-dev/Right-Proper-MCPatcher), and the live sources under `src/main/java/decok/dfcdvadstf/catframe/compact`     


Contents:
- [1 Mental model](#1-the-mental-model) 
- [2 Chain contract](#2-the-chain-contract) 
- [3 RenderContext](#3-rendercontext-reference) 
- [4 Pipeline map](#4-where-the-chain-runs-in-the-pipeline) 
- [5 Natural Textures](#5-case-study-a--natural-textures-rpnaturaltextension) 
- [6 CTM](#6-case-study-b--ctm-rpctmrenderextension-ctmrenderextension) 
- [7 Checklist](#7-development-checklist) 
- [8 Pitfalls](#8-pitfalls) 
- [9 File map](#9-file-map)

---

## 1. The mental model

CatFrame's VMM pipeline resolves a blockstate to JSON models, bakes those into `BakedQuad` lists, caches them per `BlockStateModelPart`, and — at render time — walks every quad through an **extension chain** before `QuadWriter` hands the vertices to the Tessellator.

An extension is a class implementing `IModelRenderExtension`. For each quad you get a fresh `RenderContext`; you read the environment from it and influence the outcome by **writing its output fields**: drop the quad, tint it, brighten it, swap its sprite, rewrite its UVs, inject a display matrix.

The rule that shapes everything else: **`BakedQuad` is read-only at render time.** Quads are cached and shared by every world position using the same blockstate, and the render path can run on worker threads (Beddium parallel chunk compilation). The chain — through `RenderContext` — is the only sanctioned mutation point. Keep this in mind and most of this guide feels obvious; ignore it and you get bugs that surface as "random blocks flicker".

A complete minimal extension:

```java
public final class LavaRockTopTintExtension implements IModelRenderExtension {
    public static final LavaRockTopTintExtension INSTANCE = new LavaRockTopTintExtension();

    @Override
    public void apply(RenderContext ctx) {
        if (ctx.phase != RenderPhase.BLOCK_WORLD) return;
        if (ctx.block != MyBlocks.LAVA_ROCK) return;
        if (ctx.quad.face != Direction.UP) return;
        ctx.mulColor(0xFFAA66);
    }
}
```

Register it once during client initialization (a client proxy `preInit` is the natural place):

```java
ModelRenderExtensions.register(LavaRockTopTintExtension.INSTANCE);
```

## 2. The chain contract

### 2.1 Registration and priority

The public facade is `decok.dfcdvadstf.catframe.model.render.api.ModelRenderExtensions`; the registry behind it (`ModelRenderRegistry`) is internal. The contract:

- **Smaller priority runs first.** Mod extensions default to priority `0` (`DEFAULT_PRIORITY`).
- Built-in extensions occupy negative priorities from `BUILTIN_PRIORITY_BASE = -1000` upward, in this order: FaceCull, AOCompute, LightPolicy, AOShade, GuiLight, Tint, DisplayTransform, BlockDestroy. Mods at priority 0 run after all of them; pass something like `-500` to slot in between.
- Same priority = stable registration order; a new entry appends to the tail of its group.
- **Re-registering the same instance repositions it** with the latest priority. Convenient for upgrade paths, a footgun for singletons — registering one instance twice because two code paths ran is silently accepted.
- `unregister(ext)` removes an extension; `size()` reports the chain length including built-ins.
- Registration during client init is safe (`CopyOnWriteArrayList`), but quads rendered before it won't see you.

### 2.2 Lifecycle

Per render batch ("part"), the dispatcher calls every extension in chain order:

1. `beforePart(allQuads, phase, part)` — once per part, before the quad loop. Batch-scoped setup (GL state, caches). `part` may be null on legacy 2-arg calls.
2. `apply(ctx)` — once per quad. This is where the work happens; it is the only mandatory method.
3. `afterPart()` — once per part, after the loop. Batch-scoped teardown.

If any extension sets `ctx.skip = true`, the chain **terminates immediately** and the quad is dropped — extensions later in the chain never see that quad.

### 2.3 Error isolation

Every call into an extension is wrapped in `catch (Throwable)` and logged; the chain moves on to the next link. Two consequences:

- A crashing extension degrades quietly (one log warning) instead of taking down the frame. Good for robustness, **bad for any save/restore protocol spanning extensions**: an exception in the middle can strand state your `afterPart` expected to find intact. Keep extensions self-contained.
- Don't use exceptions as control flow. If you can't decide, return without writing anything.

### 2.4 Threading and allocation discipline

The chain can run on any thread — notably Beddium worker threads via `FeatureRenderDispatcher.flushInline`. Rules:

- **No cross-thread mutable state in the extension instance.** Use `ThreadLocal` scratch buffers or write into `RenderContext`.
- **No allocation in the per-quad path.** This is the hottest loop in the game; a `new double[4]` per quad is measurable GC churn. Pre-allocate per thread — the `ThreadLocal<Scratch>` pattern both case studies use.
- Registry mutation (`register`/`unregister`) is safe against concurrent traversal by design.

## 3. RenderContext reference

From the 0.9.4 snapshot. Fields split into inputs (the pipeline fills them) and outputs (you fill them).

### 3.1 Inputs

| Field | Type | Available in | Notes |
|---|---|---|---|
| `phase` | `RenderPhase` | always | Decide here whether you care at all. |
| `quad` | `BakedQuad` | always | **Read-only.** Carries `up/vp` (model-space UVs, 0–16), `icon`, `face` (`Direction`, null for cross etc.), `solidColor`. |
| `world`, `x`, `y`, `z`, `block` | | `BLOCK_WORLD`, `BLOCK_DESTROY` | Item phases: `world = null`, `x=y=z=0`, `block = null`. |
| `stack` | `ItemStack` | item phases | null in block phases. |
| `blockstateProps` | `Map<String,String>` | block phases, when resolved | Read-only view (pane connections, stair shape, …). Don't retain across frames. |
| `itemProps` | `Map<String,Comparable<?>>` | item phases | Lazy map — reading a key triggers its provider; avoid `entrySet()/values()` full traversal. |
| `metadata` | `int` | | Filled by the pipeline when known (block meta). |
| `baselineBrightness` | `int` | always | Read-only; `effectiveBrightness()` falls back to it. |
| `aoBrightness`, `aoColorMul` | arrays | `BLOCK_WORLD` | Filled by the internal AOCompute extension; `-1` means "no per-vertex data". |

### 3.2 Outputs — this is your API

| Field | Effect | Conventions |
|---|---|---|
| `skip` | Quad dropped; chain halts | For culling. |
| `color` + `mulColor(rgb)` | 0xRRGGBB multiplier | Stackable — use `mulColor` so other extensions compose. |
| `brightnessOverride` (+ `effectiveBrightness()`) | ≥ 0 forces a lightmap value; −1 = baseline | Packed `sky << 16 \| block`. |
| `shade` | Directional shading multiplier | 1.0 = flat. |
| `iconOverride` | Swap the sprite used for UV sampling | `null` = keep `quad.icon`. |
| `uvOverride` (+ `effectiveUvOverride()`) | Per-vertex UV rewrite, model space 0–16 | See §3.4. |
| `displayTransform` | `Matrix4d` applied to vertices | Managed by built-ins for item phases; rarely touched by mods. |

### 3.3 Phases

`BLOCK_WORLD`, `BLOCK_DESTROY`, `ITEM_GUI`, `ITEM_HAND_FIRST_PERSON`, `ITEM_HAND_THIRD_PERSON`, `DROPPED_ITEM_GROUND`, `DROPPED_BLOCK_GROUND`, `ITEM_FIXED`, `ITEM_HEAD`.

Helpers: `isHandPhase()`, `isAttachedItemPhase()` (hand + head), `getDisplayKey()` (maps to the JSON `display` keys). "Why doesn't my extension fire" is almost always a phase mismatch — start every `apply` with the phase gate.

### 3.4 uvOverride in detail

The 0.9.4 channel, consumed by both the block and item writers:

- Layout `[u0,v0,u1,v1,u2,v2,u3,v3]`, matching the **pipeline's vertex call order 0..3** — not the JSON order, not texture-corner order.
- Units are **model space 0–16**, the same unit as `BakedQuad.up/vp`. The writer feeds your values to `icon.getInterpolatedU/V(...)`, so sprite padding, UV shrink, atlas mapping and animation frames remain the icon's job. You only compute atlas coordinates internally if your algorithm needs them (the Natural Textures bridge does, transiently).
- **Orthogonal to `iconOverride`**: that one picks *which sprite*, this one picks *where on the sprite*. The writer reads them side by side.
- Lifetime: valid for the chain call only (same frame, same thread). Never stash the reference.
- Allocation: hold the array in a `ThreadLocal` scratch and reuse it — the field contract says so explicitly: the render hot path must not allocate per quad.
- Not consumed in: the destroy-decal pass (its UVs are position-projected by design) and the item solid-color pass (untextured). Writing it there is harmless but pointless.
- Read it defensively via `effectiveUvOverride()` (null unless present with length ≥ 8).

## 4. Where the chain runs in the pipeline

Per submit group, roughly (`FeatureRenderDispatcher`):

```
applyBeforePart(allQuads, phase, part)
    block phases: writeBlockQuads(...)      // per quad: build ctx → registry.apply(ctx) → consume outputs → emit vertices
    item phases:  writeItemQuads(...)       // + solid-color second pass + glint replay
applyAfterPart()
```

Two details worth internalizing:

- **The glint replay re-runs the chain.** `writeGlintQuads` builds a fresh `RenderContext` per quad, runs the registry, and honors `skip`, `iconOverride` and `uvOverride` — so the glint pass overlays the normal pass exactly. In item phases with glint, your extension is called twice for the same quad; keep writes deterministic.
- **`flushInline` is the Beddium path** for block quads: it runs `applyBeforePart` + `writeBlockQuads` on the calling (worker) thread, with no GL calls. That is *the* reason for the threading rules in §2.4.

The consumption point is pleasantly boring (block writer):

```java
IIcon icon = (ctx.iconOverride != null) ? ctx.iconOverride : q.icon;
final float[] uvOv = ctx.effectiveUvOverride();
...
double U = icon.getInterpolatedU(uvOv != null ? uvOv[i * 2] : q.up[i]);
double V = icon.getInterpolatedV(uvOv != null ? uvOv[i * 2 + 1] : q.vp[i]);
```

Same shape in the item writer and the glint replay. Everything you can influence reduces to these two expressions plus the color/brightness calls above them.

## 5. Case study A — Natural Textures (`RPNaturalExtension`)

### 5.1 The goal

MCPatcher's `natural.properties` gives each block face a pseudorandom rotation (0/90/180/270°) and optional flip, stable per world position and side — so grass, sand, leaves stop looking like a tiled wallpaper. RPMCP (Right Proper MCPatcher) implements the entire feature in `NaturalTexturesEngine`; the job here was to route its output into CatFrame, because CatFrame bypasses the vanilla `RenderBlocks` path where RPMCP's mixins live.

### 5.2 The upstream contract

```java
public static void applyNaturalTexture(int x, int y, int z, Side side, IIcon texture,
                                       double[] vertexUs, double[] vertexVs)
```

Everything about this signature matters:

- The arrays are **atlas-space UVs** (raw texture coordinates — what `getInterpolatedU/V` returns) in **TL / TR / BR / BL order relative to the texture file** — not quad vertex order.
- It **mutates the arrays in place**; no return value.
- Rotation applies only to 90° multiples; `rotationAngle == 0` short-circuits inside `rotateQuadUVs`, leaving the arrays untouched.
- Mirroring swaps the U array only: `[0]↔[1]`, `[2]↔[3]`.
- Rotation is about the icon's center with an aspect correction (`aspectU = |sin·(lenV/lenU − 1)| + 1`).
- `(x==0 && y==0 && z==0)` returns immediately — RPMCP's convention for "inventory / player's hand renders".
- The sprite lookup is `naturalTexturesInfo.containsKey(texture.getIconName())` — the *name* must be defined in the pack or the call is a no-op.
- Randomness is an `intHash` chain over `(side.ordinal(), x, z, y)` — deterministic per position + side.
- `Side`'s ordinals match `ForgeDirection` / CatFrame's `Direction` (YNeg…XPos ↔ DOWN…EAST), so `Side.fromMCDirection(quad.face.ordinal())` is a legal mapping.

### 5.3 The mismatch, and the bridge design

The engine speaks atlas space + texture-corner order; `uvOverride` wants model space + quad-vertex order. Four design constraints fall out:

1. **The quad is off-limits.** Baking happens per blockstate, and the baked quads are cached and shared by every position (and thread) using that state. Natural textures are a *per-position* effect: neither bake-time nor render-time quad mutation can work — one position's rotation would leak into all of them. `uvOverride` is per-render by construction; pay the conversion cost and stay correct.
2. **Don't assume vertex order.** JSON models and the baker don't guarantee which vertex index holds TL vs BR. Classify corners by UV *value* instead.
3. **Publish conservatively.** Read the chain-inherited `uvOverride` (in case an earlier link wrote one) as the input baseline, and write a new override only when the engine actually changed something. A "no natural texture for this sprite" result must leave the inherited value alone.
4. **No per-quad allocation.** All working arrays live in a `ThreadLocal<Scratch>`: effective UVs, atlas arrays, pre-transform copies, corner index map, output payload.

### 5.4 Walkthrough

Class: `decok.dfcdvadstf.catframe.compact.mcpatcher.natural.RPNaturalExtension`. The flow in `apply(ctx)`:

**Step 0 — cheap gates first.** Phase, RPMCP's own toggle, the `(0,0,0)` convention, nulls, side mapping, and the active sprite:

```java
if (ctx.phase != RenderPhase.BLOCK_WORLD) return;
if (!ModuleConfig.isNaturalTexturesEnabled()) return;
if (ctx.x == 0 && ctx.y == 0 && ctx.z == 0) return;
if (ctx.world == null || ctx.block == null || ctx.quad.face == null) return;
Side side = Side.fromMCDirection(ctx.quad.face.ordinal());
if (side == null) return;
IIcon icon = ctx.iconOverride != null ? ctx.iconOverride : ctx.quad.icon;
if (icon == null) return;
```

Note the sprite resolution: **chain-inherited `iconOverride` first**. Under smooth graphics an earlier built-in extension has already swapped leaves to `*_opaque`, and the engine must see the sprite that will actually be sampled (it looks up by `getIconName()`).

**Step 1 — load the effective UVs, find the quad's box.** Effective = inherited `uvOverride` if present, else `quad.up/vp`; track min/max per axis across all four vertices; bail on zero-span quads.

**Step 2 — classify the four vertices into TL/TR/BR/BL.** `v` grows downward, so TL = (minU,minV) and so on. Tolerance is `span · 1e-3`:

```java
boolean atMinU = (u - minU) <= epsU;
boolean atMaxU = (maxU - u) <= epsU;
if (atMinU == atMaxU) return;               // non-corner vertex → give up
boolean atMinV = (v - minV) <= epsV;
boolean atMaxV = (maxV - v) <= epsV;
if (atMinV == atMaxV) return;
int slot;
if (atMinV) slot = atMaxU ? 1 : 0;          // top row: TR : TL
else        slot = atMaxU ? 2 : 3;          // bottom row: BR : BL
```

A duplicate slot or a missing one (`bits != 0xF`) means the quad isn't a clean corner bijection — leave it untouched.

**Step 3 — forward-map to atlas space** using the very same interpolators the writer uses, so no assumption about the icon's padding / UV-shrink internals is needed:

```java
double baseU = icon.getInterpolatedU(0.0);
double atlasSpanU = icon.getInterpolatedU(16.0) - baseU;   // ditto baseV / atlasSpanV
for (int k = 0; k < 4; k++) {              // s = ThreadLocal scratch; qIdx = TL/TR/BR/BL → vertex index
    s.us[k] = icon.getInterpolatedU(s.uv[qIdx[k] * 2]);
    s.vs[k] = icon.getInterpolatedV(s.uv[qIdx[k] * 2 + 1]);
}
```

**Step 4 — call the engine** with the atlas-space TL/TR/BR/BL arrays.

**Step 5 — did anything change?** Compare the engine output against the pre-call copies; `maxDelta <= 1e-7` means "no definition hit / 0° short-circuit" → return without writing. That's constraint 3 in action.

**Step 6 — inverse-map and publish.** The interpolator is affine in the model coordinate, so a two-point solve is exact — no knowledge of its internals required, and it stays correct across animation frames:

```java
s.out[i * 2]     = (float) ((s.us[k] - baseU) / atlasSpanU * 16.0);
s.out[i * 2 + 1] = (float) ((s.vs[k] - baseV) / atlasSpanV * 16.0);
...
ctx.uvOverride = s.out;    // self-owned ThreadLocal array, reused next quad
```

### 5.5 Registration and gating

Two hard requirements drive the wiring in `ClientProxy.preInit`:

- **Class-loading isolation.** `RPNaturalExtension` imports `com.falsepattern.mcpatcher.*`. If the class were loaded without RPMCP on the classpath, you'd get `NoClassDefFoundError` at class-load. Hence: one class per dependency family, referenced only behind a detection check.
- **Its own kill switch, plus the upstream toggle.** `CompatConfig.naturalTexturesEnabled` (default true) gates registration; the per-quad `ModuleConfig.isNaturalTexturesEnabled()` guard mirrors RPMCP's own mixins — and doubles as the guarantee that the engine's resource table is populated before it is queried.

```java
if (CompatConfig.naturalTexturesEnabled && CompactBase.isRightProperMCPatcherInstalled()) {
    ModelRenderExtensions.register(RPNaturalExtension.INSTANCE);
    logger.info("RPMCP Natural Textures bridge enabled (Right Proper MCPatcher detected).");
}
```

Registration order matters: the CTM bridge registers first, so the chain is `… built-ins → CTM → Natural`. Natural deliberately *reads* what earlier links set (Step 0), which is only coherent because it runs late.

### 5.6 Known boundaries

- **Direction-less quads are skipped** (`quad.face == null` — cross models, crops). RPMCP's vanilla mixins give those special treatment (crossed squares use `Side.YPos`, crops rotate per side); the bridge doesn't replicate that yet.
- **(0,0,0) blocks are excluded** — the engine's own convention, kept verbatim so world behavior matches RPMCP.
- **Sprite-name lookups happen on the active sprite.** With smooth graphics, leaves reach the engine as `*_opaque` (swapped earlier in the chain), so a pack needs `leaves_oak_opaque` definitions to affect them — direct-name semantics, no fallback renaming.

## 6. Case study B — CTM (`RPCTMRenderExtension`, `CTMRenderExtension`)

### 6.1 The goal

Connected Textures pick a replacement tile based on the block's neighborhood. Both RPMCP and the MCPF-heritage mods (OptiFuture / Angelica / NotFine — the MCPatcherForge lineage) already own the selection logic; the extension supplies the call site CatFrame's pipeline would otherwise skip.

The upstream entry point (RPMCP):

```java
public static IIcon getCTMIconMultiPass(IBlockAccess blockAccess, Block block,
                                        int x, int y, int z, @Nullable Side side, IIcon icon)
```

It returns a replacement icon, or the input icon when nothing matched (`blockAccess == null` → input icon). This is a pure `iconOverride` feature — no UV math involved.

### 6.2 The generic path

```java
Side side = Side.fromMCDirection(ctx.quad.face.ordinal());
if (side == null) return;
IIcon ctm = CTMEngine.getCTMIconMultiPass(ctx.world, ctx.block, ctx.x, ctx.y, ctx.z, side, base);
if (ctm != null && ctm != base) ctx.iconOverride = ctm;
```

The `ctm != base` guard keeps the chain clean: for the (overwhelmingly common) no-match case no override pointer is installed at all, so later links keep seeing "no override" instead of a redundant one.

### 6.3 The pane special case

Panes are why this bridge is more than ten lines. `PaneRenderHelper` — the classic renderer CTM packs are written against — doesn't feed the quad's icon into CTM. It uses `block.getIcon(0, meta)` as the base for all four horizontal faces and queries per side. The extension mirrors that, or packs pick the wrong tiles:

```java
if (ctx.block instanceof BlockPane) {
    Side paneSide = getPaneSide(ctx.quad.face);   // NORTH→ZNeg, SOUTH→ZPos, WEST→XNeg, EAST→XPos
    if (paneSide == null) return;                 // UP/DOWN: pane plates are not CTM-processed
    IIcon paneBase = ctx.block.getIcon(0, ctx.metadata);
    if (paneBase == null) return;
    IIcon ctm = CTMEngine.getCTMIconMultiPass(ctx.world, ctx.block,
            ctx.x, ctx.y, ctx.z, paneSide, paneBase);
    if (ctm != null) ctx.iconOverride = ctm;
    return;
}
```

(Deep-dive companion: `tmps/docs/glass-pane-uv-fix.md` explains the pane/CTM corner mess — including why this bridge ships alongside the `glass_pane_fix` resource templates rather than instead of them.)

### 6.4 The MCPF-heritage variant

`CTMRenderExtension` is the same shape against `com.prupe.mcpatcher.ctm.CTMUtils.getBlockIcon(icon, block, world, x, y, z, face)` — the 7-parameter family shared by OptiFuture (≥ 1.2.3), Angelica and NotFine. The two families live in **separate classes** so a missing dependency can never bite the other bridge at class-load time; both register through the same facade:

```java
if (CompatConfig.ctmEnabled) {
    if ((isOptiFutureInstalled() && versionMatches(...)) || isAngelicaInstalled() || isNotFineInstalled()) {
        ModelRenderExtensions.register(CTMRenderExtension.INSTANCE);
    }
    if (CompactBase.isRightProperMCPatcherInstalled()) {
        ModelRenderExtensions.register(RPCTMRenderExtension.INSTANCE);
    }
}
```

### 6.5 How the two case studies compose

Chain order is `… built-ins → CTM → Natural`. CTM (or the leaves built-in) writes `iconOverride`; Natural resolves its sprite as `iconOverride ?? quad.icon` and layers `uvOverride` on top. Because the two channels are orthogonal, natural texturing keeps working on a CTM-replaced sprite. The composition falls out of one discipline: **read effective values, write only your own channel, write only when you actually changed something.**

## 7. Development checklist

1. **Pick your channel.** Sprite → `iconOverride`. Sampling position → `uvOverride`. Tint → `mulColor`. Visibility → `skip`. Light → `brightnessOverride` / `shade`. If your feature fits none of these, it probably isn't a render extension.
2. **Write the class**: `implements IModelRenderExtension`, a singleton `INSTANCE`, `apply(ctx)` only (add lifecycle hooks only if you genuinely need batch scope).
3. **Gate order**: phase → your config / external toggles → null checks → position conventions → heavy work. Cheap rejects first; this code runs per quad, millions of times.
4. **Read → compute → write.** Never mutate `ctx.quad` or anything reachable from it. Resolve effective inputs through the chain (`iconOverride ?? quad.icon`, `effectiveUvOverride()`), never from the raw quad.
5. **Thread discipline**: scratch in `ThreadLocal`, zero allocations per quad, no shared mutable fields.
6. **Isolate hard dependencies**: one class per optional dependency family, referenced only after `Loader.isModLoaded`-style detection. Never let an optional class leak into always-loaded code.
7. **Wire it up**: config toggle in `CompatConfig` (default-on for pure compatibility features), registration in `ClientProxy.preInit` in the order you want the chain to compose, one info log line.
8. **Test the matrix**: with and without the dependency installed; toggle on/off; smooth vs fancy graphics (built-ins change what you inherit); Beddium chunk threading; a resource pack that actually defines your feature.

## 8. Pitfalls

Each of these was observed (or narrowly avoided) in this codebase:

| Pitfall | What happens | Do instead |
|---|---|---|
| Mutating `BakedQuad.up/vp` at render time | Per-position state leaks across every block sharing the state; worker threads race | Write `uvOverride` (per-render channel) |
| Assuming quad vertex order | TL/BR land in wrong slots on some models → scrambled sampling | Classify vertices by UV value |
| Reading `quad.icon` instead of `iconOverride ?? quad.icon` | You silently undo earlier links (leaves `_opaque`, CTM tiles) | Read effective values |
| Allocating per quad | GC churn in the hottest loop in the game | `ThreadLocal` scratch |
| Holding `uvOverride` / `blockstateProps` across frames | Stale references, wrong renders | Use within the call only |
| Save/restore state spanning extensions | Error isolation means `afterPart` may run with state already clobbered | Self-contained extensions; `RenderContext` fields |
| Forgetting `skip` halts the chain | Later links never run for that quad | Know your position in the order; don't rely on later links to compensate |
| Referencing optional-mod classes from always-loaded code | `NoClassDefFoundError` on class load when the dep is absent | Separate bridge class + detection gate |
| Writing an override when nothing changed | Later links lose the "no override" signal; wasted indirection | Compare first, write only on change |

## 9. File map

CatFrame core (0.9.4 snapshot, under `tmps/CatFrame-0.9.4-deobf-sources/`):

| Path | What it is |
|---|---|
| `decok/dfcdvadstf/catframe/model/render/IModelRenderExtension.java` | The interface + lifecycle docs |
| `decok/dfcdvadstf/catframe/model/render/ModelRenderRegistry.java` | Priority / lifecycle / isolation implementation |
| `decok/dfcdvadstf/catframe/model/render/api/ModelRenderExtensions.java` | Public registration facade |
| `decok/dfcdvadstf/catframe/model/render/api/RenderContext.java` | The per-quad context (fields + contracts) |
| `decok/dfcdvadstf/catframe/model/render/api/RenderPhase.java` | Phase enum + helpers |
| `decok/dfcdvadstf/catframe/model/render/pipeline/QuadWriter.java` | The consumer — how outputs become vertices |
| `decok/dfcdvadstf/catframe/model/render/pipeline/FeatureRenderDispatcher.java` | Where the chain is scheduled |
| `decok/dfcdvadstf/catframe/model/render/extension/LeavesGraphicsExtension.java` | Worked built-in: `iconOverride` for smooth-graphics leaves |

CatFrameCompat (this repo, under `src/main/java/decok/dfcdvadstf/catframe/compact/`):

| Path | What it is |
|---|---|
| `mcpatcher/natural/RPNaturalExtension.java` | Case study A — Natural Textures → `uvOverride` |
| `mcpatcher/ctm/RPCTMRenderExtension.java` | Case study B — RPMCP CTM → `iconOverride` |
| `mcpatcher/ctm/CTMRenderExtension.java` | Case study B′ — MCPF-heritage CTM (7-param `CTMUtils`) |
| `proxy/ClientProxy.java` | Registration + detection gating |
| `CompactBase.java` | `Loader.isModLoaded` mod-detection helpers |
| `../CompatConfig.java` | `enableCtm` / `enableNaturalTextures` toggles |

RPMCP side (`tmps/Right-Proper-MCPatcher-master/`): `internal/modules/natural/NaturalTexturesEngine.java`, `internal/modules/ctm/CTMEngine.java`, `internal/modules/common/Side.java`, `internal/config/ModuleConfig.java` (feature toggles).  