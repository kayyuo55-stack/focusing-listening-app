# Focusing listening app — design brief

Compiled 2026-12-02 for a CloudAgent build. Every URL and post below was found in Kong Gao's standing design library, X notes, bookmarks, reposts, or a post he shared in chat. Nothing here is invented.

This is a **listening** app, not a content generator and not a productivity chatbot. The visual and interaction bar should feel calm, tactile, and unhurried enough that a person can stay with a felt sense, sit in silence, and correct what the listener says.

## How this was compiled

- Standing library: `/workspace/projects/design-references/README.md`
- X notes: `/workspace/projects/x-notes/by-topic/` (especially `ai-video-and-creative.md`, `grok-bot-and-agents.md`, `ecommerce-and-business-ideas.md`, `misc.md`)
- Posts Kong shared directly in chat and asked to save for design (even when they were not yet filed in x-notes)
- Focusing structure only, from existing notes in `/workspace/projects/gendlin-library/gendlin-distilled.md`, `/workspace/projects/explicative-chatbot/README.md`, and `/workspace/projects/therapy-book/key-concepts.md`. Other projects were not mixed in.
- @wdycjohn X account, read-only, checked for items after 9:00 AM ET on 2026-12-02 (after the last x-notes run at 9:03 AM ET). See the last section for what was and was not found.

---

## 1. Product structure the design has to serve

These are Gendlin concepts already on file, not a new interpretation.

**Focusing** is inward bodily attention to a felt sense: stay with it, let a word or image come, check it against the body, until something shifts. Gendlin's six steps are a scaffold, not the method itself:

1. Clearing a space
2. Felt sense
3. Handle (a word, phrase, or image that fits)
4. Resonating (does this fit?)
5. Asking
6. Receiving

A **felt shift** is a bodily "give" or release, often with a breath and then a silence in which the next thing comes. The focusing attitude is friendly and non-intrusive: keep it company, "as you would keep a scared child company." The crudest rule already on file: **do not push and do not run away.** Listening by reflection is the baseline. The earlier explicative-chatbot draft already adopted Lauren Tan's "in your own words" move: say back the person's meaning in *their* words, offer it tentatively, and treat their correction as the important step.

Design consequences (from those concepts, not from invented UI trends):

- Silence, pause, and slowness are features, not empty states to fill.
- The six steps, if shown at all, should feel optional and light — a scaffold the person can leave.
- Reflections must be easy to correct. The app should never sound sure when the person is still sensing.
- No streaks, scores, forced "next step" CTAs, or race-like progress that would push the felt sense.
- Voice matters. The earlier draft already flagged that pauses are a large part of focusing; this app is explicitly for listening.

---

## 2. Standing design library (surface on any design work)

These two are Kong's standing references, saved in `/workspace/projects/design-references/README.md`. Start here.

### SVG Scene Atlas / SVG 動畫圖鑑

- Site: https://svg-scene-atlas.pages.dev/
- Source post (shared by Kong, 2026-11-26): https://x.com/GeekCatX/status/2125839486848491864
- Thread root: https://x.com/GeekCatX/status/2125839355625587046
- What it is: 101 wide-format scene animations, each a single HTML file (pure SVG + vanilla JS). Day/night cycles, wind, rain, clouds, smoke, and clickable elements. Each scene has a "copy prompt" button. The site also offers a downloadable Claude Skill covering art-style rules, motion design, music rules, a delivery checklist, and a scene skeleton.
- License: code is MIT; images and scene designs are CC BY 4.0. Commercial use and remix are allowed with credit to **「SVG 動畫圖鑑」** plus a link to the site. GitHub was listed as "coming soon" when saved.
- How it applies: this is the best saved reference for *quiet* atmosphere — environmental motion a person can sit with, not a showy intro. Use for a listening backdrop, a header, or a "clearing a space" environment. Prefer still-air, weather, and slow day/night over busy crowd scenes. If any Atlas scene or a scene made from its skill is used, keep the required credit.

### Reanimate

- Repo: https://github.com/NiazMorshed2007/reanimate
- Source post (shared by Kong, 2026-11-30, with the note that he sometimes wants to copy aspects of a good website): https://x.com/binghe/status/2127585398465626417
- What it is: takes a screen recording of an animation or motion effect from a website or app, breaks it down frame by frame, rebuilds the effect in code, and records a comparison video.
- How it applies: when the build needs to borrow a specific motion or tactile UI behavior from a site Kong likes, use this instead of describing the motion in words. Do not invent motion that was not referenced or recorded.

---

## 3. Primary visual and interaction references

These are the posts Kong bookmarked, reposted, or shared that should actually shape this app.

### Scandinavian design skill — "make the page extremely clean"

- Post (bookmark, 2026-11-24): https://x.com/dingyi/status/2125196993857565008
- Demo: https://scandinavian-design.vercel.app/ (titled "Scandinavian design — before and after"; arrow keys move between pages, D/M switch desktop and mobile)
- Install named in the post: `npx skills add ericzakariasson/scandinavian-design`
- Repo named in that command: https://github.com/ericzakariasson/scandinavian-design
- What it is: a skill dingyi bookmarked specifically to make pages "贼干净" (extremely clean), with a before/after gallery.
- How it applies: this is the closest saved style instruction to a Focusing app. Plenty of whitespace, little decoration, typography doing most of the work. Use this as the default chrome, then add atmosphere from the Scene Atlas only where it helps someone settle — not as wallpaper on every control.

### Linear / Apple Notes simplicity prompt

- Post (repost, 2026-11-02): https://x.com/Voxyz_ai/status/2117281830449942825
- What it is: a prompt Kong reposted, asking an agent to make the next website or app "as perfect as Linear's website or Apple Notes: simple purpose, simple architecture, simple design, simple implementation." It says to cut taglines, helper text, and secondary labels, and to fix the layout if a screen needs those crutches to make sense.
- How it applies: treat this as a hard constraint on copy and chrome. A listening screen should be understandable without instructional clutter. If a focusing step needs a paragraph of explanation, the layout is wrong.

### Dropline (Fish Audio) — a voice-input product whose *webpage* Kong saved

- Post (bookmark, 2026-10-20): https://x.com/dingyi/status/2112550908861313024
- Site: https://dropline.fish.audio/zh-CN/
- What it is: dingyi explicitly pointed at the webpage, not just the tool: Fish Audio's Dropline voice-input product, made "with the same approach as Opus 5.5 animation videos, except it became a webpage." The product itself is hold-a-key-to-speak voice typing that cleans fillers and self-corrections, formats for the current app, and is careful about when it writes anything at all.
- How it applies: this is the strongest saved example of a *listening / speaking* product with crafted web UI. Borrow the posture, not the marketing. One obvious talk-or-listen action. Speech can be messy; the system should be conservative about what it commits. Demonstrations of "you said this / it became that" are useful if they stay gentle. Do not fill the focusing app with Dropline's workplace-chat examples.

### "In your own words" — core listening interaction

- Source Kong already filed in the explicative-chatbot notes: https://x.com/RayFernando1337/status/2123899583071662314 (Lauren Tan's skill, cited 2026-11-21). This post was not in the x-notes topic files, but it is in `/workspace/projects/explicative-chatbot/README.md`.
- What it is: a listening move. The listener says back what it heard in the person's own words, tentatively, and the person's correction is where meaning moves.
- How it applies: this is the central interaction, not a tooltip. The UI should make a reflection visible as *provisional*, make correction easy (voice or text), and not rush past the pause after a "yes, that's it."

### Web font craft (Shu / typography as a quality bar)

- Post (bookmark, 2026-10-29): https://x.com/shuding/status/2115855028737200211
- What it is: a full agent prompt for shrinking web-font bytes without any visible change, proven with before/after pixel diffs. It treats a visual change as a regression, keeps loading behavior stable, and is careful about punctuation, italic/bold axes, and CJK (leave CJK to system fonts if that is how the site already renders).
- How it applies: typography is not decoration here; it is the medium for the person's words and the listener's reflection. Load type carefully, avoid layout shift, and plan bilingual Latin + CJK deliberately rather than as an afterthought. Use this prompt as a finishing pass once the type system is chosen.

---

## 4. Motion and "feel" references

Use these for timing and restraint. Do not import their flashiest demos into a listening session.

### LottieFiles Motion Design Skill

- Listed in a post Kong bookmarked and reposted (2026-10-31): https://x.com/thegreatest_sv/status/2116587002493542781
- Repo: https://github.com/LottieFiles/motion-design-skill
- What the post says: it teaches an agent to think like a motion director — timing, easing, choreography, and Disney's 12 principles adapted for UI. "This is where the 'feel' comes from."
- How it applies: use for micro-motion on listen/pause, a handle "fitting," or a soft shift when something resonates. Prefer small easing and still endings over bounce, anticipation, or staged launches.

### Anthropic designer motion-design prompt

- Post (repost, 2026-10-06): https://x.com/0xMovez/status/2107515767986217026
- What it is: a prompt, from an Anthropic designer (ex-Meta), that turns a model into a motion-design studio. The post itself is a video + thread, not a separate public repo in the saved text.
- How it applies: a tool for generating or refining motion once the tone is already quiet. Judge every output against the Scandinavian / Apple Notes bar, not against the "unreal" demo energy of the post.

### Bar-chart race motion (use only the pacing, not the look)

- Post Kong shared for the AI Horse Race (2026-12-01): https://x.com/stats_feed/status/2127358981366788281
- What it is: a year-counter bar-chart race: entries swap ranks as they overtake, with large running typography and play/pause plus a timeline.
- How it applies: this is a saved motion language, but it is competitive and numerical. For Focusing, take only the *control and pacing* ideas — a visible play/pause, the ability to sit on a moment, slowing down when something important is happening. Do not use racing bars, rank swaps, or scoreboard typography in the listening UI.

### LangChain design agent (edit motion, don't regenerate)

- Post (bookmark, 2026-10-27): https://x.com/LangChain/status/2115151291848564786
- What it is: a design agent that edits structured outputs (HTML slides, chart specs, animation timelines) instead of regenerating a flat image or clip. "Move the parrot left" is a one-value change.
- How it applies: if the app has motion or scene timelines (for example an Atlas-style background), keep them editable as structure, not as one-shot video.

---

## 5. Voice and audio references (capability and seriousness, not visual style)

### VoiceStudio

- Post (repost, 2026-10-26): https://x.com/binghe/status/2114667921008193663
- What it is: a local, free voice tool the post says had 87.8K GitHub stars, supporting TTS, video dubbing, speech-to-text, and audiobook production in 600+ languages, with no login. The saved post linked a screenshot, not a repo URL, so no repo is recorded here.
- How it applies: evidence that Kong pays attention to serious, local, multilingual voice tooling. Useful as a capability reference for recording, playback, and speech-to-text. Not a visual style to copy.

### Jameson Hodge vocal-tract synthesizer

- Posts (bookmark + repost, 2026-11-06 and 2026-11-07): https://x.com/jamesonhodge/status/2118733265372860826 and https://x.com/jamesonhodge/status/2119085825509954042
- What it is: "I only make serious software" — a neon wireframe UI of a vocal tract with controls for tongue, jaw, lips, and soft palate; a later post explains a physical vocal-tract model rather than stitched phonemes. The x-notes already describe the first video as a neon wireframe midsagittal view labeled SOUND PRESSURE, AIRFLOW, and MEASUREMENTS.
- How it applies: Kong saved a *serious* voice interface, not a cartoon microphone. Do not copy the neon lab aesthetic into a Focusing app. Do take the respect for voice as a bodily instrument, and the idea that a listening app can be precise without being playful.

---

## 6. Quality bar and build tools Kong already saved

These are not the look of the app. They are tools and standards he has already bookmarked for making UI that does not look AI-generated. The build should use them as a finishing and checking layer.

| Tool | Kong's source | Link | Use on this app |
| --- | --- | --- | --- |
| **Hallmark** | [thegreatest_sv, 2026-10-31](https://x.com/thegreatest_sv/status/2116587002493542781) | https://github.com/Nutlope/hallmark | A design skill "that refuses to look AI-generated"; 50 themes; checks pages in a real browser; `/hallmark redesign` rebuilds a page. Use as an anti-slop pass. Pick a calm theme, not a flashy one. |
| **Awesome DESIGN.md** | same post | https://github.com/VoltAgent/awesome-design-md | 84 design systems from real sites, each one markdown file, for "build me a page that looks like this." Prefer systems in the Linear / Notes / Scandinavian range if one is used as a reference file. |
| **Designer Skills Pack** | same post | https://github.com/Owl-Listener/designer-skills | 273 skills and 76 commands covering research, design systems, UI, and interaction. |
| **Graphify** | same post | https://github.com/Graphify-Labs/graphify | Design memory from past work, PDFs, and screenshots. Useful later if Kong starts collecting Focusing UI references. |
| **Huashu Design** | same post | https://github.com/alchaincyf/huashu-design | One sentence in, several directions out; the post says it shows 6 directions and you pick 3. Good for exploring options, not for shipping a launch animation. |
| **Blender Agent Skills** | same post | https://github.com/EL4CTEO/blender-skills | 3D pipeline. Not needed for a calm listening UI unless a specific scene requires it. |
| **Astryx** (Meta design system for agents) | [0xMovez, bookmark, 2026-11-08](https://x.com/0xMovez/status/2119497605088419884) | MCP: https://astryx.atmeta.com/mcp | 150+ accessible React components with dark mode; 7 themes the post names: neutral, butter, chocolate, matcha, stone, gothic, y2k. If this system is used at all, **neutral** or **stone** are the only themes that fit a Focusing app. Skip gothic and y2k. The post's point is UI that "doesn't look like AI built it." |
| **Redraft** | [0xCodez, bookmark, 2026-11-05](https://x.com/0xCodez/status/2118469887941030027); also on Kong's todo list | https://getredraft.vercel.app | Chrome extension: open a site, pick a style, agents rebuild the page live; copy a style from one site onto another; undo or copy CSS. Use only if there is a concrete site to restyle toward, not as a fishing expedition. |
| **replica** (UI-clone scorer) | [GitTrend0x, bookmark, 2026-11-09](https://x.com/GitTrend0x/status/2119754529650389358) | https://github.com/albertirgi/replica | Give an agent a site, screenshot, or recording; it recreates the UI and scores layout, style, pixels, and motion until it passes. Use if cloning a specific approved reference. |
| **Unslopping a vibecoded website** | [koppkev, bookmark, 2026-11-17](https://x.com/koppkev/status/2122633959888851130) | https://details.so/mcp | Kong bookmarked this as a website-unslop example. Run a pass so the app does not look like default generated UI. |
| **Reverse-engineer any app skill** | [Vaibhav Sisinty, bookmark, 2026-11-16](https://x.com/VaibhavSisinty/status/2122366618705797317) | (post is a weekly skills roundup; no separate repo was expanded in the saved note) | Same family as Reanimate / replica: study a real app's behavior when Kong names one to copy, rather than guessing. |

---

## 7. Secondary references — do not set the look from these

These are real saves, but they are the wrong primary aesthetic for a Focusing listening app. Listed so the build does not ignore them or over-weight them.

- **50 interactive websites** (bookmark, 2026-10-19): https://x.com/crypto_oldk/status/2112063460540571687 — a list of sites "you can wander for hours" (live satellites, window views, museums, data stories, music maps). This shows Kong likes pages worth lingering in. It is not a visual system. If used at all, take the *linger-able* quality, not a random site from the list.
- **open-3d-skills / 3D website kit** in the same GitTrend0x post: https://github.com/Moh4696/open-3d-skills — three.js scenes, scroll-driven films, cursor-following characters. Too much like a 3D exhibition unless a single quiet scene is clearly justified.
- **Spark Radix** (repost, 2026-10-29): https://x.com/sparkjsdev/status/2115852543708536881 — WebGPU Gaussian-splat renderer on three.js. Same caution.
- **Atlas + Fable + three.js** (repost, 2026-11-13): https://x.com/XRarchitect/status/2121336108370014266 — 3D world experiments. Interesting for optional environments, not for session chrome.
- **POSE & CHARACTER Atlas** (used by Kong on 2026-11-24 for a different project): https://x.com/xiaohu/status/2125153518713741467 — https://ai-pose-gallery.anhao.app/ — 4,345 pose / outfit / portrait references. Only relevant if the app ever needs a consistent listener figure. Do not use it to style the interface.
- **Arcade 3.0** (bookmark, 2026-11-18): https://x.com/carolinedclark/status/2123099914200862828 — an "AI video playground for marketing teams." Not this product.
- **DeepStarts "9 things to build with Claude"** (repost, 2026-12-02): https://x.com/DeepStarts/status/2128103135671410953 — a general build list (editors, CRM, Notion-like notes). Not a visual reference. The "your own Notion — only the features you need" line is consistent with cutting chrome, and that is all.

---

## 8. Key takeaways for the build

1. **Clean first, atmosphere second.** Scandinavian cleanliness and Linear / Apple Notes simplicity are the default. SVG Scene Atlas atmosphere is invited in only where it helps someone settle.
2. **Quiet motion, or none.** Wind, light, breath-scale easing, and still endings. No bounce, no race, no launch spectacle. Reanimate any specific motion Kong later points at.
3. **Silence is part of the interface.** Give listening and pausing a distinct, uncluttered state. Do not auto-advance, auto-suggest, or fill the quiet with helper text.
4. **The person's words are the typography.** Reflections appear in their language, marked as tentative, and are easy to correct. Treat type, bilingual layout, and font loading as a first-class system (see the shuding prompt).
5. **Voice-first, conservative, and serious.** Dropline is the saved example of a crafted voice-product page: one clear action, messy speech in, careful text out, nothing written when it is unsure. VoiceStudio and the Hodge posts reinforce serious voice tooling, not a toy microphone aesthetic.
6. **Do not push, and do not run away.** No gamified progress. If the six steps appear, they are a soft scaffold the person can ignore.
7. **Anti-slop is a requirement.** Hallmark, unslop / details.so, replica scoring, and typography pixel-diffs exist in Kong's saves for this reason. The app must not look like default generated UI.
8. **Credit when required.** If Scene Atlas scenes or skill-made scenes are used, credit 「SVG 動畫圖鑑」 and link https://svg-scene-atlas.pages.dev/.

---

## 9. What was checked and not found

- **X after 9:00 AM ET on 2026-12-02:** the last x-notes run was at 9:03 AM ET. Read-only checks of @wdycjohn posts/reposts after 14:00 UTC and of the latest bookmarks found no new design, UI, typography, or listening-app references. Later public reposts included a One Piece trailer, the Lumine 2 game-agent post Kong had already asked about, and unrelated news. None belong in this brief.
- **XRarchitect "recursive / encapsulative" post** previously cited in chat as https://x.com/XRarchitect/status/2125360053356236950 was **not found** on X when looked up for this brief (the post is missing or no longer public). It is not used here.
- **VoiceStudio's GitHub URL** was not in the saved post (only a screenshot). Do not assume a repo path.
- Posts Kong has saved about writing critique, data brokers, or other products were left out as not design references for this app.
