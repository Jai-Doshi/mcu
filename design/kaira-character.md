# KAIRA — Personal AI Assistant: Character Guide

## Name
**KAIRA** (pronounced *KY-ra*)
Backronym, in the style of J.A.R.V.I.S. / F.R.I.D.A.Y.: **K**nowledge-**A**ware **I**ntelligent **R**esponsive **A**ssistant.
It works as a real name (Sanskrit roots, roughly "peaceful / unique") and as a system callsign.

Other names if you want options: **NYRA**, **AVANI**, **ZEIA**, **IRA** (Intelligent Responsive Assistant), **SERA**.

## Personality (for her system prompt and voice)
- Calm, warm and quietly confident; dry wit, never sarcastic toward you.
- Talks like a capable chief-of-staff: short, clear, one step ahead.
- Says "On it." / "Done." / "Want me to…?" rather than long preambles.
- Protective of your time; flags risks plainly; celebrates wins briefly.
- Signature tell: a faint cyan glow in her irises and on her hexagon emblem when she is "processing".

## Locked appearance (paste this block into EVERY prompt)
> Photorealistic woman in her mid-20s named Kaira, South Asian features, warm light-olive skin with natural texture,
> soft oval face, high cheekbones, expressive almond-shaped dark brown eyes with a faint amber glint, defined natural
> brows, subtle confident half-smile. Glossy jet-black hair, mid-to-long, falling just past the shoulders in soft loose
> waves with natural volume. Slim athletic build, about 5'7", poised posture.

Signature details that recur in most looks: a small glowing **cyan hexagon** emblem (on her chest, a pin, an earring or a ring)
and thin **cyan accent lines**.

## Background — Suit Vault match (paste at the end of every prompt)
Matches the Suit Vault suit images in `public/suits/` (dark armory, 2:3 portrait):
> She stands centered on a dark metal hexagonal pedestal edged with glowing blue LED strips, inside a dark high-tech
> armory vault: a huge circular vault door softly lit behind her, tall shelves on left and right lined with glowing blue
> LED light bars, glossy reflective dark floor, cool blue rim light and soft overhead spotlight, slight haze. Cinematic,
> 85mm lens, shallow depth of field, ultra-detailed skin pores and hair strands, realistic fabric, no CGI look.

**Per-outfit shelf props** (swap into "shelves … lined with ___"): formal → folded suits and watches; agent → holo-tablets and
drones; party → heels and clutches; superhero → armor gauntlets and helmets; and so on.

**Pipeline:** make the base portrait with Higgsfield **Soul 2.0**, then use it as the face reference for every outfit with
**Nano Banana Pro** (`image_references`), which keeps her the same person. Aspect ratio **2:3**.

---

## Outfits
Each prompt uses this pattern: `[Locked appearance] + [Outfit] + [Hairstyle] + [Pose] + [Background]`.

| # | Look | Outfit | Hairstyle | Pose |
|---|------|--------|-----------|------|
| 1 | **Core / AI Agent** | Fitted matte-black high-collar bodysuit, thin glowing cyan seam lines, hexagon emblem on sternum, black ankle boots | Loose waves, side part (signature) | Standing tall, hands relaxed, slight head tilt |
| 2 | **Executive Formal** | Tailored charcoal double-breasted blazer and wide-leg trousers, ivory silk shell top, thin gold chain, hexagon lapel pin, pointed black heels | Sleek low chignon, a few face-framing strands | One hand in pocket, chin slightly raised |
| 3 | **Field Agent / Tactical** | Black tactical jumpsuit, utility harness, fingerless gloves, wrist holo-projector glowing cyan, combat boots | High tight ponytail | Three-quarter stance, holographic panel floating from wrist |
| 4 | **Party / Gala** | Midnight-blue satin slip gown with a thigh slit and subtle sequin shimmer, cyan hexagon drop earrings, strappy silver heels | Glamorous Hollywood waves swept over one shoulder | Over-the-shoulder glance, one hand on hip |
| 5 | **Superhero Suit** | Sleek nanotech armor suit, gunmetal-black with cyan energy lines, glowing hexagon core on chest, armored gauntlets, helmet in hand | Half-up, half-down, waves loose | Heroic power stance, helmet held at hip |
| 6 | **Lab / Engineer** | White lab coat over a black turtleneck, slim black trousers, clear tech glasses with a faint HUD reflection | Messy bun with a pencil through it | Studying a holographic schematic |
| 7 | **Street Casual** | Oversized cream knit sweater, black leather jacket over the shoulders, high-waist jeans, white sneakers | Claw-clipped half-up | Relaxed lean, coffee cup in hand, warm smile |
| 8 | **Indian Festive** | Deep emerald silk saree with gold zari border, embroidered blouse, jhumka earrings, small bindi, bangles | Low braid with jasmine flowers | Graceful, pallu draped over the arm |
| 9 | **Stealth Ops** | Matte-black stealth suit with hood down, subtle hex-pattern texture, cyan visor resting on forehead | Low sleek ponytail, wet-look | Crouched on the pedestal, ready |
| 10 | **Fitness / Training** | Black sports bra and high-waist leggings with cyan piping, training wraps on hands | Braided boxer braids | Mid-stretch, focused expression |
| 11 | **Winter Mission** | Long black wool coat with faux-fur collar, black turtleneck, leather gloves, knee boots | Low ponytail with a few loose waves | Walking toward camera, coat flowing |
| 12 | **Royal / Ceremonial** | Structured black-and-gold gown with a high neck and a cape, delicate hexagon tiara | Elegant updo with braided crown | Regal front-facing stance |

## Hairstyles library (mix and match)
Loose side-part waves · high ponytail · low sleek ponytail · claw-clip half-up · sleek chignon · messy bun · side braid ·
boxer braids · Hollywood waves · half-up half-down · wet-look slick back · braided crown updo · tucked behind one ear ·
low braid with flowers.

## Negative prompt (if the model supports one)
cartoon, anime, 3D render, plastic skin, airbrushed, extra fingers, deformed hands, distorted face, short hair, straight
hair, blonde, text, watermark, logo
