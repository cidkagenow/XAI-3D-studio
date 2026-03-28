# XAI-3D Studio

**Tagline:** "See the AI think — in 3D"

An interactive 3D visualization platform that explains AI decision-making in real-time,
built for game developers, animators, and AI practitioners who think spatially.

---

## The Problem

Most XAI (Explainable AI) tools output flat charts, bar graphs, and text logs.
But game devs and animators already live in 3D space — they need to see AI reasoning
**where it's actually happening**: inside the scene, on the character, in the world.

---

## The Vision

You drop in an AI model (or connect to one via API).
The tool renders the AI's internal state — attention, confidence, decision weights,
feature importance — as interactive 3D objects you can orbit, zoom, click, and replay.

- Watch an NPC decide which path to take and **see the influence field** around it
- Watch a pose generator output a motion and **see which reference frames it attended to**
- Walk through a neural net's layers as a **navigable 3D graph**

---

## Target Users

| User | Pain | XAI-3D Solves |
|------|------|---------------|
| Indie game dev | "Why is my NPC doing that?" | 3D decision map over the level |
| Animator using motion AI | "Why did it choose this pose?" | Attention field on character skeleton |
| ML student / researcher | "How does this model work?" | Interactive 3D neural net explorer |
| Studio AI team | "Show the client what the AI sees" | Shareable 3D explanation snapshots |

---

## Core Features (MVP)

### 1. Neural Network 3D Explorer
- Load any ONNX / TensorFlow.js / PyTorch model
- Render layers, neurons, and connections as a 3D graph
- Click any node → highlight activation value + top-contributing inputs
- Animate forward pass step by step

### 2. Attention Map Visualizer (3D)
- Upload image or 3D scene + transformer model
- Render attention weights as glowing heatmap projected onto the 3D surface
- Scrub through attention heads with a timeline slider

### 3. Game AI Decision Viewer
- Connect via WebSocket to a running game (Unity / Unreal plugin)
- Overlay influence maps, pathfinding weights, threat zones as 3D volumes in real-time
- Pause, rewind, and replay AI decision frames

### 4. Pose / Animation AI Explainer
- Feed a motion diffusion model or pose estimator
- Show probability clouds of limb positions as ghosted 3D meshes
- Visualize denoising steps collapsing into the final pose

### 5. Snapshot & Share
- Export any 3D explanation view as a shareable link or embedded iframe
- Studio tier: embed XAI views directly in your own app via iframe API

---

## Tech Stack

### Web App (Primary)
```
Frontend:   React + React Three Fiber (Three.js)
Rendering:  WebGPU (fallback WebGL)
AI Runtime: ONNX.js / TensorFlow.js (client-side inference)
Backend:    Node.js + FastAPI (Python for heavy model ops)
Auth:       Clerk or Auth0
Payments:   Stripe (subscriptions)
DB:         PostgreSQL (users, projects, snapshots)
Realtime:   WebSocket (game plugin bridge)
Deploy:     Vercel (frontend) + Railway or Fly.io (backend)
```

### Desktop App (Pro Tier — Phase 2)
```
Shell:      Electron
Benefit:    Local model inference, no upload needed, offline use
```

---

## Architecture Overview

```
User uploads model / connects live source
            |
    [Model Adapter Layer]
    ONNX | TF.js | WebSocket (game) | REST API
            |
    [XAI Engine]
    - Extract activations, attention, gradients
    - Compute SHAP / GradCAM / saliency
    - Convert to 3D-renderable data structures
            |
    [3D Renderer — React Three Fiber]
    - Scene graph of AI state
    - Interactive controls (orbit, click, scrub)
    - Annotation overlays
            |
    [User]  ←  orbit / click / replay / export
```

---

## Build Phases

### Phase 1 — MVP (8 weeks)
- [ ] Neural net 3D explorer (ONNX models)
- [ ] Attention map on images (ViT / CLIP)
- [ ] Basic auth + Stripe free trial
- [ ] Web app, deployed

### Phase 2 — Game & Animation (6 weeks)
- [ ] Unity WebSocket plugin (game AI bridge)
- [ ] Pose AI explainer (skeleton + probability clouds)
- [ ] Snapshot & shareable links

### Phase 3 — Desktop + API (4 weeks)
- [ ] Electron wrapper
- [ ] Embed API (iframe + JS SDK)
- [ ] Team workspaces

---

## Subscription Storyboard

See section below.

---

---

# Subscription Storyboard

## Scene 1 — Landing Page (Unauthenticated)

```
+----------------------------------------------------------+
|  [Logo] XAI-3D                    [Log in]  [Start Free] |
+----------------------------------------------------------+
|                                                          |
|   "See the AI think — in 3D"                             |
|                                                          |
|   [Hero: animated 3D neural net rotating slowly,         |
|    nodes lighting up as a forward pass plays]            |
|                                                          |
|   [Start for free — no credit card]                      |
|                                                          |
+----------------------------------------------------------+
|  Used by game devs, animators, and AI researchers        |
|  [Logo row: Unity | Unreal | Blender | HuggingFace]      |
+----------------------------------------------------------+
```

---

## Scene 2 — Free Trial Starts (Sign Up)

```
User clicks "Start Free"
        |
  [Sign up with Google / GitHub / Email]
        |
  Account created — lands in Dashboard

+------------------------------+
|  Welcome, [Name]             |
|  You're on the FREE plan     |
|  Trial ends in: 14 days      |
|                              |
|  [Upload your first model]   |
|  [Try the demo model]        |
+------------------------------+
```

Free plan limits:
- 1 model loaded at a time
- Max 50MB model size
- No real-time game bridge
- No snapshot export
- Watermark on embeds

---

## Scene 3 — The "Aha" Moment

```
User loads a model → sees their neural net in 3D for the first time
        |
  Clicks a neuron → sees activation values light up
        |
  Tries to export snapshot →

+-------------------------------------+
|  [Lock icon]                        |
|  Snapshots are a Studio feature     |
|                                     |
|  Upgrade to share your 3D views,    |
|  remove watermarks, and connect     |
|  live to your game engine.          |
|                                     |
|  [See Plans]   [Maybe later]        |
+-------------------------------------+
```

---

## Scene 4 — Pricing Page

```
+----------------------------------------------------------+
|                    Choose Your Plan                      |
+----------------------------------------------------------+
|                                                          |
|   FREE           INDIE            STUDIO                 |
|   $0/mo          $19/mo           $79/mo                 |
|                                                          |
|   1 model        10 models        Unlimited models       |
|   50MB limit     500MB limit      5GB limit              |
|   No export      Snapshot export  Snapshot + iframe API  |
|   Watermark      No watermark     No watermark           |
|   -              -                Live game bridge       |
|   -              -                5 team seats           |
|   -              Email support    Priority support        |
|                                                          |
|   [Current]      [Start Indie]    [Start Studio]         |
|                                                          |
+----------------------------------------------------------+
|  Need more? API plan ($199/mo) — embed XAI in your app   |
|  Enterprise? [Contact us]                                |
+----------------------------------------------------------+

Annual billing: save 2 months (shown as toggle at top)
```

---

## Scene 5 — Checkout (Stripe)

```
User clicks "Start Indie"
        |
  [Stripe checkout modal]
  - Card details
  - "You won't be charged until your 14-day trial ends"
  - Clear cancel-anytime note
        |
  Payment confirmed →

+-------------------------------------+
|  You're on Indie!                   |
|                                     |
|  Trial ends: April 11, 2026         |
|  Then: $19/mo (cancel anytime)      |
|                                     |
|  [Go to Dashboard]                  |
+-------------------------------------+
```

---

## Scene 6 — Trial Ending (Email + In-App)

```
Day 11 of 14 — automated email:
  Subject: "3 days left on your XAI-3D trial"
  Body:    Recap of what they built, 1-click upgrade CTA

Day 14 — in-app banner:
+--------------------------------------------------+
|  Your trial ends today.                          |
|  Add a payment method to keep your projects.     |
|  [Upgrade now]   [Export my data first]          |
+--------------------------------------------------+
```

---

## Scene 7 — Downgrade / Cancel Flow

```
Settings → Billing → Cancel plan

+---------------------------------------------+
|  Are you sure?                              |
|                                             |
|  You'll lose:                               |
|  - Snapshot exports                         |
|  - Live game bridge                         |
|  - Access to 9 of your 10 saved models      |
|                                             |
|  [Pause instead — $5/mo, keeps your data]   |
|  [Cancel anyway]                            |
+---------------------------------------------+

If cancelled:
  - Downgrades at end of billing period
  - Data retained 90 days (can reactivate)
  - Exported snapshot links stay live 30 days
```

---

## Revenue Model Summary

| Plan | Price | Annual | Key Conversion Trigger |
|------|-------|--------|------------------------|
| Free | $0 | — | Trial hook |
| Indie | $19/mo | $190/yr | Export / watermark removed |
| Studio | $79/mo | $790/yr | Game bridge / team seats |
| API | $199/mo | $1,990/yr | Embed in own product |

Projected MRR at 500 paying users (mix): ~$20,000/mo

---

## Next Steps

1. Validate the concept — show the landing page to 10 game devs / animators, ask "would you pay $19/mo for this?"
2. Build the neural net 3D explorer MVP (React Three Fiber + ONNX.js)
3. Set up Stripe + auth (Clerk) before launch
4. Launch on ProductHunt + indie game dev communities (r/gamedev, itch.io devlogs)
