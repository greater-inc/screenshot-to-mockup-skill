---
name: figma-screenshot-to-tokens
description: Recreate a UI screenshot (or any reference image) as a fully editable Figma file using the Figma MCP `use_figma` tool — either token-driven (a variable collection plus text styles, with every fill/space/radius/text bound to those variables) or as a fast build that follows an inherent constant-based system. Use this skill whenever the user wants to "rebuild this screenshot in Figma", "turn this image into a Figma design", set up a Figma design token / variable system, create text styles linked to variables, or recreate a dashboard, app screen, or marketing page as native editable Figma layers — even if they don't say the word "token" or "skill". Also use it whenever charts, sparklines, or data viz need to be editable vectors in Figma rather than flat images.
---

# Screenshot → Editable Figma Build

Rebuild a reference image as a native, editable Figma file. There are two build modes, chosen in preflight:

- **Token mode** — create a variable collection + text styles and **bind every property to them**. Slower / more expensive, but a real linked design system.
- **Fast mode** — no variables or styles; elements draw from a shared set of JS constants so the result is internally consistent. Faster / cheaper, but promoting to a real token system later is a manual step.

Either way the order is: **preflight → (tokens → styles) → layout shell → sections → charts → verify**, all through `Figma:use_figma` (Figma Plugin API via JS).

## Preflight — ask ONE question at a time

Ask these as a short back-and-forth: pose one question, **wait for the answer, then ask the next.** Do not dump all the options and trade-offs in a single opening message. Skip any question the user has already answered (e.g. they pasted a file URL, or already said "no tokens").

**Q1 — Reference image.** Confirm the user actually attached a screenshot / reference image. If nothing is attached (just a request like "rebuild my dashboard"), ask them to attach it before doing anything else — don't build from a verbal description. A URL to a live page is an acceptable substitute, but you still need a visual.

**Q2 — Where should the file live?** Only ask if the user didn't already give a file URL.
- **URL given** → extract the `fileKey` from `figma.com/design/:fileKey/:name?node-id=...` and use it.
- **No file yet** → you'll create one with `Figma:create_new_file` (`editorType:'design'`), which needs a `planKey`. If they named a team/org, use it. Otherwise call `Figma:whoami`: one plan → use its `key`; multiple → **ask which team/org (and project) to create it in.** Confirm a file name. Capture the returned `fileKey` for all later calls.

**Q3 — Token system or fast build?** Present this as a single choice and state the trade-off *here* (not earlier):
- **"Yes — tokens + linked styles"**: *"This builds a full variable collection and text styles with everything bound to them, so global changes are one edit. Heads up: it takes longer and uses more tokens (cost) because every element is wired up and verified."*
- **"No — fast build"**: *"This skips variables and styles and builds straight from a consistent internal palette/scale. It's faster and uses fewer tokens, but later changes to the 'system layer' (colors, spacing, type) may have to be done manually per element."*

Record the answer as **MODE = token | fast**. It determines whether Phases 1–2 run and which boilerplate the build uses.

**Then:** load the Figma tools (`tool_search` "create edit design figma" → `use_figma`, `create_new_file`, `whoami`, `get_design_context`), create the file if needed, and inspect it once with a `use_figma` call that **returns** a JSON string (page name, existing children/collections/styles). Finally, study the screenshot: palette, spacing rhythm, type scale, section tree, and a build width (1440 is a safe desktop default).

---

## Phase 1 — Token system  *(MODE = token only)*

Create one variable collection (e.g. "Dashboard Tokens"), rename the default mode, then create variables grouped by `/`:

- **Colors** (`COLOR`): `color/bg/*`, `color/border/*`, `color/text/{primary,secondary,tertiary,on-accent}`, `color/accent/*`, `color/chart/*`, `color/data/{positive,negative}`, `color/brand/*`.
- **Units** (`FLOAT`): `space/{xxs,xs,sm,md,lg,xl,2xl}`, `radius/{sm,md,lg,full}`.
- **Typography primitives**: `font/family/sans` (`STRING`="Inter"), `font/weight/{regular,medium,semibold,bold}` (`STRING`, valid Inter style strings — see gotcha), `font/size/{xs..3xl}` (`FLOAT`).

```js
function hex(h){h=h.replace('#','');return {r:parseInt(h.slice(0,2),16)/255,g:parseInt(h.slice(2,4),16)/255,b:parseInt(h.slice(4,6),16)/255};}
const col = figma.variables.createVariableCollection('Dashboard Tokens');
const mode = col.modes[0].modeId; col.renameMode(mode,'Dark');
const v = figma.variables.createVariable('color/bg/card', col, 'COLOR');
v.setValueForMode(mode, hex('#2a2a2a'));
```

## Phase 2 — Text styles bound to tokens  *(MODE = token only)*

Create text styles and **bind** `fontSize`, `fontFamily`, and `fontStyle` to the typography variables. Load Inter weights first.

```js
for (const w of ['Regular','Medium','Semi Bold','Bold']) await figma.loadFontAsync({family:'Inter',style:w});
const s = figma.createTextStyle();
s.name='Heading/Section'; s.fontName={family:'Inter',style:'Medium'};
s.fontSize=20; s.lineHeight={unit:'PERCENT',value:120};
s.setBoundVariable('fontSize',  V['font/size/xl']);
s.setBoundVariable('fontFamily',V['font/family/sans']);
s.setBoundVariable('fontStyle', V['font/weight/medium']);
```

Default set: `Heading/Page`, `Heading/Section`, `Nav/Section-Label`, `Nav/Item`, `Metric/Hero·Large·Card·Inline`, `Label/Strong`, `Body/Default·Secondary`, `Caption`, `Button`.

> **LINKING IS THE DELIVERABLE, NOT THE TOKENS.** A variable or style that exists but is never referenced is a **failure** (this is the most common bug). In token mode: never write a literal fill, font, or spacing value on a built node. Every fill goes through `fillVar()`, every text node through `T()` (which applies a bound style), and key spacing/radii through `setBoundVariable`. You will prove this in Phase Verify.

## Phase 3+ — Build the layout (multiple calls)

Build top-down with auto-layout. Split across calls (`code` caps ~50k chars). Return node IDs you'll need so later calls can `getNodeByIdAsync` them. Typical split: (a) shell = root + nav + body(sidebar+main); (b) nav; (c) sidebar; (d) header + first card; (e) remaining cards/sections; (f) charts; (g) verify.

**Auto-layout fill rules:** main-axis fill → `layoutGrow=1`; counter-axis fill → `layoutAlign='STRETCH'`; hug → `*AxisSizingMode='AUTO'`. Use `primaryAxisAlignItems='SPACE_BETWEEN'` for left/right clusters; wrap "icon+label" in an inner hug frame so space-between only splits the two groups you want.

**The layout code is identical in both modes — only the helper definitions differ.** Use `T(...)`, `fillVar(...)`, and the spacing helper everywhere; never inline raw values. Pick the matching boilerplate below.

## Charts & sparklines — editable vectors, not images

Render charts/sparklines as real vector paths via `figma.createNodeFromSvg(svgString)`. Compute points in JS from normalized fractions; build a line path and an area path (`linePath + ` L W H L 0 H Z``) with a `linearGradient` fill. Axis labels are **real text nodes** (`Caption`), not SVG `<text>`. Use `stroke-dasharray` for "previous period" lines. Chart vectors are the **one allowed place** to carry literal hex colors (from the palette) — the verify pass ignores them.

## Phase Verify

1. `Figma:get_design_context` on the root node → screenshot + code. Compare to the reference; fix discrepancies; re-verify.
2. **Token mode only — prove the links.** Scan the tree and fix anything unbound *before* declaring done:

```js
const root = await figma.getNodeByIdAsync(ROOT_ID);
const bad = [];
const inChart = n => { let p=n; while(p){ if(p.name && /chart|plot|spark/i.test(p.name)) return true; p=p.parent; } return false; };
root.findAll(n=>{
  if (n.type==='TEXT' && !n.textStyleId) bad.push('unstyled text: '+n.name);
  if ((n.type==='FRAME'||n.type==='RECTANGLE') && Array.isArray(n.fills))
    n.fills.forEach(f=>{ if(f.type==='SOLID' && !(f.boundVariables&&f.boundVariables.color) && !inChart(n)) bad.push('unbound fill: '+n.name); });
  return false;
});
return JSON.stringify({ unlinked: bad.length, sample: bad.slice(0,40) });
```

A clean run returns `unlinked: 0`. Anything listed means a node was built with a literal value — go bind it (or apply the right style) and re-run.

---

## Boilerplate — TOKEN mode

Paste at the top of every build call (Phases 1–2 must exist first):

```js
const all = await figma.variables.getLocalVariablesAsync();
const V={}; all.forEach(v=>V[v.name]=v);
const styles = await figma.getLocalTextStylesAsync();
const S={}; styles.forEach(s=>S[s.name]=s);
for (const w of ['Regular','Medium','Semi Bold','Bold']) await figma.loadFontAsync({family:'Inter',style:w});
const fillVar=(n)=>figma.variables.setBoundVariableForPaint({type:'SOLID',color:{r:0,g:0,b:0}},'color',V[n]);
const sp=(node,field,token)=>node.setBoundVariable(field, V[token]); // e.g. sp(frame,'itemSpacing','space/lg')
const svg=(s)=>figma.createNodeFromSvg(s);
async function T(chars, styleName, colorVar){
  const t=figma.createText(); t.fontName={family:'Inter',style:'Regular'}; t.characters=chars;
  await t.setTextStyleIdAsync(S[styleName].id); t.fills=[fillVar(colorVar)]; return t;
}
```

## Boilerplate — FAST mode

No variables or styles. A shared constants block IS the system — reuse it everywhere so a later migration to variables is mechanical. Keep the SAME token-ish names so `T('Heading/Section', ...)` reads identically.

```js
function hex(h){h=h.replace('#','');return {r:parseInt(h.slice(0,2),16)/255,g:parseInt(h.slice(2,4),16)/255,b:parseInt(h.slice(4,6),16)/255};}
const C = { 'bg/nav':'#131313','bg/canvas':'#1e1e1e','bg/card':'#2a2a2a','bg/control':'#333333',
  'text/primary':'#f2f2f2','text/secondary':'#9b9b9b','text/tertiary':'#6b6b6b',
  'accent/blue':'#2f7de1','data/positive':'#54b87f','data/negative':'#ef7a70' };
const SPC = {xxs:4,xs:8,sm:12,md:16,lg:24,xl:32,'2xl':40};
const RAD = {sm:6,md:8,lg:10,full:999};
const TYPE = { 'Heading/Page':{s:20,w:'Semi Bold',lh:120}, 'Heading/Section':{s:20,w:'Medium',lh:120},
  'Nav/Item':{s:14,w:'Regular',lh:140}, 'Label/Strong':{s:14,w:'Semi Bold',lh:140},
  'Body/Default':{s:14,w:'Regular',lh:140}, 'Body/Secondary':{s:13,w:'Regular',lh:140},
  'Caption':{s:12,w:'Regular',lh:140}, 'Metric/Card':{s:30,w:'Semi Bold',lh:110}, 'Metric/Hero':{s:40,w:'Regular',lh:110} };
for (const w of ['Regular','Medium','Semi Bold','Bold']) await figma.loadFontAsync({family:'Inter',style:w});
const fillVar=(n)=>({type:'SOLID',color:hex(C[n])});        // literal fill, same call site as token mode
const sp=(node,field,token)=>{ node[field]=SPC[token.split('/')[1]]; }; // numeric spacing/radius
const svg=(s)=>figma.createNodeFromSvg(s);
async function T(chars, styleName, colorKey){
  const d=TYPE[styleName]; const t=figma.createText();
  t.fontName={family:'Inter',style:d.w}; t.characters=chars; t.fontSize=d.s; t.lineHeight={unit:'PERCENT',value:d.lh};
  t.fills=[fillVar(colorKey)]; return t;
}
```

> In fast mode, color args are keys like `'bg/card'` / `'text/primary'` and spacing tokens like `'space/lg'` still route through `sp(...)`. Keeping the call sites identical means switching a build to token mode later is mostly swapping the boilerplate block.

---

## Critical gotchas (these cost real time)

- **`resize()` locks auto-layout sizing to FIXED.** Calling `node.resize(w,h)` on an auto-layout frame switches its sizing modes to FIXED. If a frame must hug its content, set `primaryAxisSizingMode='AUTO'` *after* any resize, or it collapses (symptom: a row shrinks to ~10px and clips its children). Re-assert the parent's `counterAxisSizingMode='AUTO'` too.
- **Build charts at final layout width.** A growing/`STRETCH` chart frame isn't at final width until its siblings exist; a fixed-width SVG child won't reflow when the frame later shrinks. Build the width-determining sibling first, *or* delete and rebuild the plot + axis labels after layout settles (`ca.width` reads the reflowed value).
- **Inter weight strings use spaces:** `"Semi Bold"`, `"Extra Bold"` — never `"SemiBold"`. Applies to `fontName.style`, the `font/weight/*` token values, and `setBoundVariable('fontStyle', ...)`.
- **`use_figma` runs in a fresh JS context every call.** Only the Figma document persists. Re-fetch variables/styles and re-define helpers at the top of every call.
- **`console.log` isn't returned.** End with `return JSON.stringify({...})`.
- **Load fonts before setting `characters` / `textStyleId`.** Set `t.fontName` (a loaded weight) before `t.characters`, then `await t.setTextStyleIdAsync(...)`.
- **`setCurrentPage` is unsupported** — use `await figma.setCurrentPageAsync(page)`.

## Quality bar

- **Token mode:** Phase Verify returns `unlinked: 0` — every fill is bound to a color variable, every text node uses a bound style, key spacing/radii reference unit tokens. Tokens existing is not enough; they must be referenced.
- **Fast mode:** no variables/styles created; every color/space/type value comes from the shared `C`/`SPC`/`RAD`/`TYPE` constants (no scattered one-off literals), so the design is internally consistent.
- Charts and icons are editable inline-SVG vectors, not raster images.
- Auto-layout throughout, so it reflows when content changes.
- Final screenshot visibly matches the reference (nav, sidebar selected state, metric cards, chart shapes, legends).
