<p align="center">
  <img src="banner-github-social.png" alt="Omnius — gold hypercube with a blazing red eye" width="100%">
</p>

# Omnius Vessara

**Every body, portable.**

Omnius Vessara is the character-body layer of the Omnius family: a canonical, portable packet for a fictional person's body — skeleton, mesh, morphs, expressions and visemes, materials, hair, garments, rig, recipe, and license/provenance manifest — plus adapters that render and convert it wherever that character needs to exist. Persona sculpts her, Beatstorm puts her on stage, Tephra gives her a radio booth, Gather gives her a profile, Freeport ships her in a game. One body, owned by her creator, moving between worlds. Persona is the first consumer.

## Cornerstones

- **Modularity** — body packet spec, fitting/blending/rigging library, and per-engine adapters (browser, Godot, Unity, Unreal, Blender) as separate pieces.
- **Interconnectivity** — every Omnius service consumes the same packet; third parties can too. GLB/VRM carriers, Omnius recipe + provenance on top.
- **Flexibility** — local-first, CPU fallback, rented GPU when you choose it; license-clean built-in path, external engines optional and never bundled.
- **Ownership** — your character's body is a file you keep. No platform owns her face.

Vessara also houses **Vessara Watch**: perception packets that let AI watch video the way SongSense lets it hear music — shots, scenes, keyframes, pose tracks, and narrative timelines, with audio delegated to SongSense on one shared timeline. Bodies out, scenes in, same vocabulary. Watch identity is taught, not scraped: portable cast bibles carry who a character is, character identity is primary, real identity is self/consented only, and there is no biometric stranger ID. Watch also plans reference-to-asset extraction between timestamps — poses/animation, garment recipes, hair parameters, camera/lighting from licensed reference, with provenance on every asset and no likeness or branded-design replication.

## Philosophy

Vessara follows the Omnius cornerstones: modularity, interconnectivity, and flexibility, alongside ownership and portability, open source wherever possible, public disclosure, and forks welcome — "Don't like the rails? Get the fork out." Design the whole platform first, reward good-faith and small actors, keep extra fun strictly opt-in, no crypto (internal credits only), fair credit, provenance IDs advertised openly, and measure twice, cut once. License-barred tools are never bundled into the MIT release.

## Omnius Packet Protocol

Vessara packets are planned to travel over the shared **Omnius Packet Protocol** — a common envelope with capability negotiation, a shared timeline, Maxivisor scoped tokens, Collab grants, and signed packets (design stage; spec v0.1 planned). Modules degrade gracefully standalone, so nothing is forced to depend on the whole family to be useful.

## Age boundaries and terms

Vessara bodies are generated fictional people: generating adult content or adult body packets is **21+**, and every character is a fictional adult aged 21 or older. Non-generated adult material handled through Vessara or Vessara Watch is **18+**. Verified SFW generated content (including SFW packets) may be any age. If publicly displayed generated content is reported as not actually SFW, it is always removed from public display pending review, and reinstated only if verified SFW. Omnius-wide, the floors are: **adult generation is 21+**; **non-generated adult material is 18+**; and **verified SFW generation and general/SFW use have no Omnius age floor** (any age, subject to the law and any service-specific floor in the canonical terms). The canonical Terms of Service and Privacy Policy live in [Omnius Legal](https://github.com/Cere-Tech/Omnius-Legal) — if this document and Legal ever disagree, Legal wins.

## Status

Design stage. Spec first; extraction from Persona's Sculpt pipeline once it proves quality on rented hardware.

## The Omnius family

Vessara is one part of [Omnius](https://github.com/Cere-Tech) — open tools you own, built by CereTech: Persona (characters), Gather (social), Freeport (game store), Beatstorm (music creation), Tephra (AI-DJ radio), SongSense (music packets for AI), Maxivisor (identity/SSO, credits, messaging, and admin around a hardened core), Collab (the builder's go-between), Vessara (character bodies), and Legal (unified plain-English Terms/Privacy).

MIT licensed. By CereTech.
