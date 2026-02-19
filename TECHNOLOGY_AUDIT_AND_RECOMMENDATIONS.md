# Technology Audit & Recommendations: Scientific Paper-to-Visualization Pipeline

## Current Stack Assessment

| Layer | Current Tool | Strength | Weakness |
|-------|--------------|----------|----------|
| 3D Rendering | Three.js | Web-native, accessible | Limited physics, manual modeling |
| Shaders | Custom GLSL | Full control | Not real physics simulation |
| PDF Display | PDF.js | Standard, reliable | Basic highlighting only |
| Build | Vite | Fast, modern | N/A |
| Data | JSON manifests | Flexible | Manual authoring |
| Extraction | LLM (Claude) | Understands context | Non-deterministic |

---

## Technology Alternatives Analysis

### 1. AI-GENERATED VISUALS

| Tool | Use Case | Pros | Cons | Verdict |
|------|----------|------|------|---------|
| **ComfyUI + ControlNet** | Generate reference images from paper figures | Can create stylized scientific illustrations | Not interactive, no 3D, no provenance | **Use for concept art only** |
| **Stable Diffusion 3D** | Generate 3D meshes from text | Emerging capability | Poor scientific accuracy, hallucinations | **Not recommended for scientific viz** |
| **DALL-E / Midjourney** | Concept visualization | Fast iteration | No accuracy, no source tracing | **Ideation only** |

**Recommendation:** AI image generation is unsuitable for scientific visualization requiring accuracy. Use only for early-stage concept exploration, never for final output.

---

### 2. PHYSICS SIMULATION

| Tool | Use Case | Pros | Cons | Verdict |
|------|----------|------|------|---------|
| **NVIDIA Omniverse** | Real-time physics, USD pipeline | Industry standard, accurate physics | Heavy, requires GPU, not web-native | **Overkill for web app** |
| **NVIDIA PhysX (WASM)** | Rigid/soft body physics | Accurate, fast | Complex integration | **Consider for v2** |
| **Cannon.js** | Web 3D physics | Lightweight, Three.js compatible | Limited soft-body | **Good for basic mechanics** |
| **Taichi.js** | Differentiable physics | Can model fluid membranes | Experimental | **Research candidate** |
| **Custom Helfrich solver** | Membrane physics | Exact model from paper | Must build from scratch | **Ideal for accuracy** |

**Recommendation:** For Rayleigh-Plateau instability specifically:
1. **MVP:** Shader-based approximation (current) — visually plausible, not physically accurate
2. **V2:** Implement simplified Helfrich energy minimization in WebGL compute shaders
3. **Research:** Partner with computational biophysics lab for validated simulation

---

### 3. SCIENTIFIC VISUALIZATION FRAMEWORKS

| Tool | Use Case | Pros | Cons | Verdict |
|------|----------|------|------|---------|
| **Mol\*** | Molecular structures | PDB support, web-native | Focused on molecules, not organelles | **Not ideal for mitochondria** |
| **VTK.js** | Scientific viz | Volume rendering, isosurfaces | Steep learning curve | **Consider for EM data** |
| **ParaView Glance** | Web scientific viz | Powerful, open source | Heavy, complex | **For power users only** |
| **CellPACK/Mesoscope** | Cellular modeling | Biologically accurate | Not real-time, not web | **Reference only** |
| **Allen Cell Explorer** | Cell visualization | Real data, beautiful | Specific to Allen data | **Inspiration** |

**Recommendation:** Three.js remains best choice for web-based interactive visualization. Supplement with:
- VTK.js for volumetric EM data display
- Custom shaders for membrane dynamics

---

### 4. HYBRID ARCHITECTURE (RECOMMENDED)

```
┌─────────────────────────────────────────────────────────────────────┐
│                        RECOMMENDED STACK                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐             │
│  │   EXTRACT   │───▶│   SIMULATE  │───▶│   RENDER    │             │
│  └─────────────┘    └─────────────┘    └─────────────┘             │
│         │                  │                  │                     │
│         ▼                  ▼                  ▼                     │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐             │
│  │ Claude API  │    │ WASM Physics│    │  Three.js   │             │
│  │ (text→JSON) │    │ (Helfrich)  │    │  + R3F      │             │
│  └─────────────┘    └─────────────┘    └─────────────┘             │
│         │                  │                  │                     │
│         ▼                  ▼                  ▼                     │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐             │
│  │ Deterministic│    │ Pre-compute │    │ Custom GLSL │             │
│  │ Fallback    │    │ + Real-time │    │ Shaders     │             │
│  └─────────────┘    └─────────────┘    └─────────────┘             │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Specific Recommendations

### IMMEDIATE (This Sprint)

1. **Fix Provenance System**
   - Every 3D element MUST link to source sentence
   - Add `data-source-paragraph` attribute to all meshes
   - Implement click → highlight in PDF panel

2. **Add Quantitative Accuracy**
   - Display scale bar (nm/µm)
   - Show pearl dimensions: 320-480nm width, 0.8-1.3µm spacing
   - Add timeline showing 2-second transition

3. **Correct Terminology**
   - Replace "physics simulation" with "physics-inspired animation"
   - Add disclaimer: "Visualization approximates dynamics; not validated simulation"

### SHORT-TERM (Next Month)

4. **Implement Deterministic Extraction**
   - Regex-based extraction for known paper structures
   - LLM as enhancement layer, not primary
   - Version-lock extraction outputs

5. **Add Validation Layer**
   ```javascript
   // Every visual claim must pass:
   {
     claim: "Pearl width 320-480nm",
     source: "Figure 1F, Sturm et al.",
     page: 3,
     confidence: "CITED" | "INFERRED" | "ESTIMATED"
   }
   ```

6. **ComfyUI for Reference Images**
   - Use ONLY for generating stylized concept diagrams
   - Feed paper figures through ControlNet for consistent style
   - Never use AI-generated images as "data"

### MEDIUM-TERM (Next Quarter)

7. **WASM Physics Module**
   - Implement Helfrich membrane energy:
     ```
     E = ∫ [κ/2 (H - H₀)² + κ̄K + σ] dA
     ```
   - Pre-compute stable states for common parameters
   - Real-time interpolation in browser

8. **Multi-Scale Rendering**
   - LOD system: cell → mitochondria → cristae
   - Seamless zoom transitions
   - Context preservation at all scales

9. **Validation Dashboard**
   - Side-by-side: visualization vs paper figure
   - Automated comparison metrics
   - Human review queue for discrepancies

### LONG-TERM (6+ Months)

10. **Partner with Domain Experts**
    - Collaborate with Bhalla lab (NCBS) for validated models
    - Use published simulation parameters
    - Cite computational methods

11. **EM Data Integration**
    - Import FIB-SEM datasets (like Figure 4F)
    - VTK.js for volume rendering
    - Register 3D model to real data

---

## Tools NOT to Use

| Tool | Why Not |
|------|---------|
| **AI image generators for final output** | No accuracy guarantees, hallucinations |
| **Game engines (Unity/Unreal)** | Overkill, not web-native, wrong physics |
| **Blender for real-time** | Not interactive, manual process |
| **Generic physics engines** | Don't model membrane mechanics |

---

## Success Metrics

| Metric | Current | Target |
|--------|---------|--------|
| Source traceability | ~30% | 100% |
| Quantitative accuracy | Unknown | Validated against paper |
| Physics fidelity | Visual approximation | Energy-minimized stable states |
| Load time | ? | < 3 seconds |
| Mobile support | None | Touch-enabled |

---

## Implementation Prompt

Use this prompt to implement the recommended changes:

```
TASK: Update the Mitochondrial Pearling Digital Twin visualization

PRIORITIES (in order):
1. SOURCE PROVENANCE - Every visual element must link to paper text
2. QUANTITATIVE ACCURACY - Use exact values from Sturm et al.
3. TERMINOLOGY CORRECTION - Don't claim "simulation" for approximations
4. DETERMINISTIC EXTRACTION - Reduce LLM dependency

SPECIFIC CHANGES:

A. Data Layer
- Add to each 3D entity:
  {
    id: "pearl-001",
    sourceText: "Pearl width of 320–480 nm and peak-to-peak distance of 0.8–1.3 µm (Figure 1, F and G)",
    page: 3,
    figure: "1F",
    confidence: "CITED",
    measurementType: "experimental",
    nValue: "13-25 events per cell type"
  }

B. Visual Layer
- Add scale bar showing nm/µm
- Label pearl dimensions on hover
- Color-code by confidence:
  - Green = CITED (direct from paper)
  - Yellow = INFERRED (derived from paper)
  - Red = ESTIMATED (not in paper)

C. Interaction Layer
- Click any pearl → show source quote in sidebar
- Click sidebar quote → highlight corresponding 3D element
- PDF panel scrolls to relevant passage

D. Physics Layer
- Rename "physics simulation" to "dynamic visualization"
- Add tooltip: "Animation inspired by Rayleigh-Plateau instability.
  For validated simulation, see Gonzalez-Rodriguez et al., 2015"
- Future: Implement actual Helfrich energy minimization

E. Validation Layer
- Add audit mode showing:
  - Which elements have sources
  - Which are inferred
  - Which need review
- Export validation report as JSON

DO NOT:
- Use AI-generated images as scientific data
- Claim simulation accuracy without validation
- Add features not traceable to paper
- Use fake measurements
```

---

## Audit Checklist (Run After Implementation)

### A. Provenance Audit
- [ ] Every mesh has `sourceText` attribute
- [ ] Every `sourceText` matches paper verbatim
- [ ] Click any element → source displays
- [ ] Click source → element highlights
- [ ] PDF syncs to relevant page

### B. Accuracy Audit
- [ ] Pearl width matches 320-480nm
- [ ] Peak spacing matches 0.8-1.3µm
- [ ] Transition time ~2 seconds shown
- [ ] Three mechanisms visualized (pressure, tension, elasticity)
- [ ] Two classes shown (calcium-associated, stretching-associated)

### C. Terminology Audit
- [ ] No false "simulation" claims
- [ ] Confidence levels displayed
- [ ] Inferred elements marked
- [ ] Disclaimers present

### D. Technical Audit
- [ ] Loads in < 3 seconds
- [ ] Works on mobile (basic)
- [ ] No console errors
- [ ] Manifest validates against schema

---

## References for Implementation

1. **Helfrich Model:** Helfrich W (1973). Z Naturforsch C 28:693-703
2. **Rayleigh-Plateau in Membranes:** Bar-Ziv R, Moses E (1994). Phys Rev Lett 73:1392-1395
3. **Mitochondrial Elasticity:** Gonzalez-Rodriguez D et al. (2015). Phys Rev Lett 115:088102
4. **Three.js Best Practices:** https://threejs.org/manual/
5. **Scientific Viz Standards:** https://www.nature.com/articles/s41592-020-0731-1
