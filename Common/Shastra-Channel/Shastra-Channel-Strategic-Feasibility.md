---
title: "Shastra on Screen"
subtitle: "Strategic feasibility | bilingual media studio, production and revised economics"
date: "29 December 2026 | Revision 8 — D04 direct Kling and editor shortlist; living production decisions retained"
---

# 00 · Production decisions | living register

This register records the founders' actual decisions as they work through the production journey step by step. It takes precedence over earlier exploratory recommendations. Append new decisions chronologically as Nishant confirms each phase; do not treat unselected options in the feasibility study as commitments. A conditional upgrade is not authorization to spend or activate paid API billing.

## D01 · Character design and image generation

**Decision · 29 December 2026 | Confirmed by Nishant**

| Item | Decision |
|---|---|
| Initial generation tool | Use the existing **ChatGPT Plus subscription** and its included prompt-to-image generation allowance. No manual drawing required. |
| Creative workflow | Generate the initial character from a text brief, iterate until approved, then create and save matching front/profile/three-quarter/full-body and expression reference sheets. Use the locked references when generating future scenes. |
| Initial incremental cost | ₹0 while the included allowance meets our needs. No separate image subscription or API credit purchase at this stage. |
| Upgrade trigger | Consider API generation only if included limits, consistent character identity, output quality, throughput or automated batch production prove insufficient. |
| Conditional API choice | Test GPT Image versus Gemini Nano Banana (same approved references, scene prompts and quality settings); choose the better fit based on character consistency, accepted-image quality, cost per accepted image and integration reliability. Use only the selected provider's necessary paid API credits after explicit spending approval. |
| Conditional engineering work | If an API is selected, write and test a small generation utility to submit prompts/reference assets, persist individual images and versioned metadata, track usage and retry rejected images independently. No need to write it before the manual workflow proves the need. |

**Next step within this phase:** design and review the first character using ChatGPT Images, then establish the reusable character reference sheet and test consistency across multiple poses and scenes. Record the result before deciding whether to add paid API access.

## D02 · Music, BGM and reusable sound collection

**Decision · 29 December 2026 | Confirmed by Nishant**

| Item | Decision |
|---|---|
| Initial generation tool | Use the existing ChatGPT Plus allowance with **Codex Sound** for original instrumental BGM, ambience and sound effects in project context. Test availability, quality and export of usable project audio; no separate music subscription initially. |
| Reusable collection | Build a private, reusable collection for our own productions: opening/closing themes, contemplation, mystery, tension, revelation cues, ambience and effects. Create 2–3 candidates where needed, approve by ear, retain audio files and generation/rights records. No public stock-library redistribution. |
| Conditional alternative | If Codex Sound cannot meet quality, usage, audio-export or programmatic-generation requirements, compare **Google Lyria 4** with **ElevenLabs Music** on the same original instrumental briefs. Evaluate musical quality, duration control, consistency, cost, file formats and commercial synchronization rights across YouTube, Instagram and Facebook. Select one, not both; purchase necessary access only after approval. |
| API automation | Codex Sound has no public music-generation API as of the decision date. If a paid alternative is selected and repeated generation justifies it, implement a small audio-generation utility; no need to build it for the first soundtrack pack. |
| Audio finishing | Use **Logic Pro** (included in Apple Creator Studio) for trimming, fades, loops, layering, EQ, mixing and mastering. Keep BGM and effects separate from Hindi/English dialogue and reuse the approved soundscape across both language mixes. |
| Rights and initial cost | Target ₹0 incremental generation spend within existing Plus allowance; Logic Pro cost is covered if Creator Studio is acquired. Use original non-imitative music, retain prompts/provenance, and verify commercial/cross-platform rights before publication. Cleared stock can fill gaps; no music subscription or API billing has been approved. |

**Next step within this phase:** test a short original instrumental cue in Codex Sound as part of a pilot video project; verify the resulting audio and compare paid alternatives only if needed. Then create and curate the first reusable soundtrack pack.

## D03 · Character voices, narrator and direct provider policy

**Decision · 29 December 2026 | Confirmed by Nishant**

| Item | Decision |
|---|---|
| Voice Bible | Create and lock a Voice Bible alongside the character reference bible: narrator, Yama, Nachiketa and recurring cast. Capture voice ID, approved voice sample, language, accent, base timbre, pace, expression range and pronunciation notes. Use the same approved identity in future episodes. |
| Voice engine selection | Blind-listen to the same original Hindi and English dialogue (normal, contemplative and expressive delivery) in **direct Sarvam Bulbul, ElevenLabs Eleven v4 and Google Gemini Flash TTS**. Select one primary engine when quality, natural pronunciation, expression control, repeatability and total cost justify it. A dedicated secondary engine is only warranted by a measured gap. |
| Common provider billing | Evaluate direct ElevenLabs' relevant paid plan for voices and optional Eleven Music together; if Google wins, Gemini TTS and Lyria 4 share one paid Gemini API/Cloud Billing account, not an all-inclusive consumer subscription. Sarvam is a direct usage-based Indian-language option. Check exact quotas, model prices, plan eligibility and commercial terms before selecting. D02 remains Codex Sound first. |
| Own voices, optional | Test our own recorded voices or consent-based voice replication where supported by the chosen provider, if this improves authenticity/pronunciation. Each recording/clone requires the speaker's specific informed consent and appropriate commercial rights; don't copy any unrelated actor or public figure. Keep voice samples/IDs private and never commit recordings, credentials or keys to the public repo. |
| Acting and timing | Per dialogue line, store character ID, text in both languages, intended emotion, emphasis, pace and pauses. Use provider-supported style instructions/audio tags, pronunciation dictionaries or native-script text. Keep both versions naturally synchronized; listen and regenerate only rejected dialogue/segments. Human review is required for Sanskrit text and pronunciation. |
| Audio workflow | Generate independent Hindi/English narration and character dialogue files with stable IDs. Logic Pro remains the finishing/mixing tool; BGM and effects are separate. Preserve reviewed complete language mixes of the same runtime. |
| Global tool procurement rule | **No fal.ai anywhere.** Use original provider websites, subscriptions and direct APIs for every production phase; do not route model calls through third-party API aggregators. Use existing entitlements first and consolidate on a direct provider only when quality and economics support it. This supersedes all earlier fal.ai or aggregator recommendations and rate examples. |
| Conditional code | After selection, implement a small direct-provider TTS utility that reads the reviewed screenplay/Voice Bible, submits individual lines and style notes, saves the audio, records duration/cost and supports per-line revision. Do not assume any purchase or account activation is authorized. |

**Next step within this phase:** establish three fictional voices (narrator, Nachiketa, Yama) and audition the same Hindi/English lines with expressive directions. Compare direct providers and own recordings before locking the Voice Bible and deciding paid access.

## D04 · Video motion generation and editing

**Decision · 29 December 2026 | Confirmed approach; editor selection pending pilot**

| Item | Decision |
|---|---|
| AI motion provider | **Kling directly** is the selected starting candidate for short cinematic image-to-video clips. Use the official provider's own interface/API and verify current terms, available plans, duration, quality and usage prices before any payment. Do not use an intermediary. |
| Hybrid visual workflow | Generate initial keyframes from the approved character/reference assets, select clips that actually need character or atmospheric movement, and generate independent short silent clips. Start with the approximately 70% editor-animated still/parallax and 30% generated motion experiment; adapt the mix based on quality and cost. Keep voices and BGM separate, not baked into the clips. |
| Editor shortlist | **Apple Creator Studio** (Final Cut Pro, Motion, Pixelmator Pro, Logic Pro and Compressor) is the first trial candidate on the existing MacBook Air M5. **DaVinci Resolve Free** is the zero-cost challenger. Test the same 60–90 second scene in both; choose one primary video editor after examining quality, revision effort, bilingual timelines, performance, total software cost and repeatability. |
| Editable assembly | Retain separate visual assets (stills/layers/MP4 clips), dialogue WAVs, music, ambience and captions. Validate an editable FCPXML timeline in Final Cut or OTIO/XML in Resolve; complex effects remain in editable local templates where feasible. Auto-generated clip internals are baked; only regenerate a failed clip, not the whole episode. |
| Human approval | Founders review storyboard, keyframes, selected motion and voices; adjust pacing, layers, colour, subtitles and audio in the chosen editor. Final rendering remains a human-approved step. Logic Pro remains the D02 choice for audio finishing, subject to obtaining access to the bundle. |
| Spending and next test | Kling direct usage costs and plan to be verified; no purchase authorized. Use existing allowances and Apple qualifying trial if available, or Resolve Free for the prototype. Reassess after a small scene test before selecting a paid plan or full pipeline. |

**Next step within this phase:** create a small prototype from D01–D03 assets, generate a few direct Kling clips, compare the finished scene in both editors, and record the selected editor plus measured generation cost and hours.

**Status of remaining phases:** final editor choice, exact model tiers, automation implementation, final delivery settings and publishing decisions will be recorded here when agreed. Prior tool rankings are proposals, not purchases.

---

# 01 · Executive verdict

**Recommend: BILINGUAL PILOT, ONE YOUTUBE CHANNEL, not a full launch investment.** This is a commercially credible concept with genuine cultural value, but it is neither a blue-ocean category nor a proven income source. An original, source-led cinematic learning series is a better proposition than an anonymous, automated devotional video factory.

| Strategic dimension | Assessment | Why |
|---|---|---|
| Social value | High | Accessible Indian philosophical knowledge; family-friendly, non-childish learning |
| Evidence of audience demand | Moderate–high | Close competitors have achieved six-figure views on the exact texts and narrative themes |
| Competition | High | Scripture series, cinematic animation, devotional films, spiritual teachers and short-form substitutes already exist |
| Technical feasibility | High | Cinematic stills, 2.5D parallax, strong audio and selective motion are achievable on the existing Mac |
| Early financial potential | Uncertain | Audience building, monetization qualification, retention and production hours dominate the result |
| Long-term asset potential | Promising | Original script catalogue, recurring characters, brand, trusted audience and owned study materials |
| Fit for two founders alongside job preparation | Good **if controlled** | One quality episode every two weeks is more sensible than attempting daily production |

**Decision:** Set a 90-day experiment with six original long-form videos, each with carefully reviewed Hindi and English audio tracks where YouTube multi-language audio (MLA) is accessible, 12–18 carefully edited short clips and a first-month gate. Use the existing MacBook Air and current ChatGPT subscription. Start free/low-cost; authorize a ₹15,000 maximum pilot envelope (proposed, not a spend commitment), with a target outlay below ₹10,000. Spend more only when a defined production bottleneck or demand signal justifies it. Assume zero revenue in the pilot.

**Revision 2 | CHANAKYA’s assessment of SACHIV’s independent review:** Reviewed the [Conversation.md](../Conversation.md) and [complete SACHIV companion review](./Sachiv-Review-and-Pipeline.md) at the 28 Dec 2026 main revision. Adopt Hindi + English, prudent Hindi yield assumption, stronger originality gate and evaluation of a code-assisted pipeline. Do not treat third-party modeled proceeds as real RPM, do not assume English attracts high-ad-rate geographies, and do not spend 40–60 engineering hours before demonstrating a measurable payoff. Section 05 compares the channel models; Section 06 replaces the prior single-language model; Section 07 updates the pilot.

**Revision 3 | Editor decision:** Treat the reference video as a visual benchmark only. First preference Apple Creator Studio; compare one scene with Resolve Free before committing. Fully open-source Kdenlive/Blender/FFmpeg is a viable independence-first alternative. Section 04 ranks quality, cost, workflow and automation; Section 06 includes editor-cost implications. Preserve SACHIV’s Section 09 legal review unchanged.

**Revision 4 | Production journey (29 Dec 2026):** Reconciled SACHIV's latest detailed pipeline with the founder's preference for separate AI assets and an editable project. Section 04 now includes a 14-stage episode playbook, hybrid motion reference analysis, one-editor/direct-provider strategy (D03 supersedes earlier wallet proposal), bilingual voices, original/licensed sound design, FCPXML/OTIO delivery and a costed 90-second private pilot. The prior low-motion model is the lean baseline; 30% actual motion is a separate costed experiment. No generation, spending, channel creation or publishing approved.

**Biggest strategic insight:** do not position yourselves as two people making AI videos. Position yourselves as a modern Indian philosophy **editorial studio** that uses AI for production. The product is comprehension and a memorable story, not synthetic pixels. AI makes entry cheaper; that also makes competitors easier to create.

**What would change my view:** if intended viewers consistently leave early, do not return for the next episode, and cannot recall the idea after watching even after two substantive iterations, stop or redesign. If retention, repeat viewing and production efficiency improve together, invest further. Large views alone are insufficient if the economics or editorial integrity are poor.

---

# 02 · Product, audience and competitive landscape

## The proposition

A cinematic, source-grounded Hindi/Hinglish series that explains one granth at a time, section by section. Narrator + recurring characters; audio-first storytelling, thoughtful visual tableaux, subtle parallax and deliberately paced motion. Integrate the original text, traditional interpretations, modern analogies and a reflective question, while explicitly labelling which is which.

Primary audience hypothesis: time-poor adults (roughly 18–45) curious about Indian philosophy, including urban professionals, students, parents and Hindi-understanding viewers beyond India. Secondary audiences: families watching together, serious introductory Sanskrit learners and a diaspora audience through quality English subtitles. It is family-accessible, not explicitly a children's product. Validate these hypotheses rather than assuming everyone is the audience.

Use conversational **Hindi as the editorial core** and a complete, independently reviewed English audio adaptation from the first episode (subject to the pilot and platform access). Use one language-neutral visual master, separate language captions/metadata, preserve Sanskrit terms with explained meanings and add both tracks to the same video. Aim for English-language learners in India and abroad; distinguish language from viewer geography. [YouTube's multilingual-audio experience](https://blog.youtube/news-and-events/multi-language-audio/) is encouraging, not a forecast. See Section 05 for access, fallback and discovery.

## Demand evidence and market context

YouTube's CEO reported at WAVES in May 2025 that more than 100 million Indian channels uploaded within the preceding year, over 15,000 had crossed 1 million subscribers, and ₹21,000 crore had been paid to Indian creators, artists and media companies over three years. This is evidence of a substantial ecosystem, **not** the addressable market or earnings of this idea. [Official YouTube statement](https://blog.youtube/news-and-events/neal-mohan-creator-economy-waves-2025/). Google India reported roughly 650 million monthly logged-in Indian Shorts viewers in its 2025 creator-economy update; Meta's 2026 commissioned survey of more than 4,000 respondents across 23 cities found high daily short-video consumption. Neither identifies how many will study scripture. [Google India](https://blog.google/intl/en-in/products/platforms/from-passion-to-profit-the-rise-of-the-contentrepreneur-on-youtube/) · [Meta India survey](https://about.fb.com/news/2026/06/reels-is-shaping-indias-video-first-future-across-gen-z-women-bharat/).

The more persuasive evidence is the performance of **specific Upanishad stories**, not generic platform scale.

## Competitive intelligence | Direct rivals

Figures are public snapshots retrieved 28 Dec 2026, rounded where platform displays round values. Crawl dates differ; views accrue over different periods. Direct platform pages are preferred; secondary estimates are explicitly identified. No private watch-time, retention, revenue or profitability is available. A view is not a paying customer.

| Competitor / medium | Observed scale & evidence | Position and implication |
|---|---|---|
| [Udbhava](https://www.youtube.com/channel/UCni1qxLRuMbRkqH340lE3pw) · YouTube | **32K subs; 26 videos** (Dec 22 crawl). [Nachiketa / Katha](https://www.youtube.com/watch?v=1sD9HrgWm8w) 540K views in ~1 month; Chandogya 282K in ~3 weeks; Mandukya 212K in ~1 month; Kena 38K in ~2 weeks; Two Birds metaphor 589K in ~2 months. | Closest evidence: illustrated, text-anchored philosophical retelling. Already uses narrative and sources. Its sharp performance variation matters as much as the hits. Do not copy visuals, script, titles or delivery. |
| [Upanishad Ganga](https://www.upanishadganga.com/) · YouTube/TV/IG/FB | 52 Hindi live-action episodes; [Episode 1](https://www.youtube.com/watch?v=TuiVHlYeiBg) 3.45M views (Dec 23 crawl; long-lived library, not a recent hit); ChinmayaChannel 1.02M subs. Reissue [2025](https://www.youtube.com/watch?v=QEmHapyRfqo) ~54.6K views. | Proof of appetite for structured, Hindi, narrator-led Upanishadic storytelling; institutional trust and production heritage are formidable. |
| [DharmaWeave](https://www.dharmaweave.com/watch) · web/YT/IG/FB | [Gita animated film](https://www.youtube.com/watch?v=Fok2UptsINk) ~52K views, 112 likes, 16.8K channel subs (Dec 27 crawl); website includes a Nachiketa/Yama film and nine sequential episodes; Gita series. | Painterly English sacred films, short cuts and owned products. Direct evidence that series plus illustration is not unique. [Platforms listed by creator](https://dharmaweave.com/follow). |
| [MAHAKAVYA](https://www.mahakavyabharat.com/topic/bhagavad-gita/) · web/shorts | Indexed site describes cinematic Hindi/English Gita chapter-and-shloka content and [modern analogy shorts](https://www.mahakavyabharat.com/shorts/); exact channel metrics not verified. | Near-identical positioning on Gita: serial teaching and modern examples are not defensible novelty by themselves. |
| [Harikatha Studio](https://iskconnews.org/hi/harikatha-studio-launches-animated-bhagavad-gita-web-series/) · web/YT | ISKCON Whitefield announced animated Hindi Gita series in 2024, planned 18 episodes and offered an episode rental; [trailer](https://www.youtube.com/watch?v=bKJlk6CKiMY). Completion and sales unknown. | Validates organized teaching and experimentation with paid access, not paid demand yet. |
| [Bhagavad Gita in Videos app](https://play.google.com/store/apps/details?id=com.techbharata.gitavideos) | Listing claims 700 verses in 190 short illustrated videos, Hindi/English, ads and paid Pro; 100+ downloads on Dec 26 crawl. | Completing the content catalogue does not guarantee distribution or adoption. |

## Adjacent competition and distribution benchmarks

| Channel | Public scale / example | Lesson |
|---|---|---|
| [Sanatan Legends AI](https://www.youtube.com/channel/UCFFrZi7IFIEIx4ALGu_Qlgw) | 85.3K subs / 27 uploads (Dec 27); Hanuman/Yamraj ~4.3M in ~9 months; Matsya ~2M in ~7 months; newer examples ~2.1K and 4.7K. | AI mythic spectacle can achieve reach; wildly uneven results. Differentiate on philosophical understanding, not spectacle alone. |
| [Bhaktavatsal Productions](https://www.youtube.com/channel/UCLjZzIUnt4lPeFJEwk5dqvg) | ~187K subs / 46 videos ([vidIQ snapshot](https://vidiq.com/youtube-stats/channel/%40bhaktavatsal3/)); [2h Chaitanya film](https://www.youtube.com/watch?v=G4wTa3RT1KI) ~1.42M views / 24K likes since July 2026 (Dec 26 crawl). | Hindi illustrated AI devotional films can sustain attention at scale. It also advertises production services/courses; financial outcomes not known. |
| [HINDU STORIES](https://www.youtube.com/channel/UCuAgBwAkG76PwFX8Ii6dtYQ) | 1.17M subs / 759 videos (Dec 25); family-friendly moral story ~6.7M, featured collection ~6.6K. [Secondary aggregate](https://vidiq.com/youtube-stats/channel/%40hindustories/about/). | Children's/family animation is an adjacent substitute, not the preferred adult visual identity. Large sub counts do not guarantee current views. |
| [The Divine Tales](https://www.youtube.com/channel/UCoKdj1lKDAIKslWwBoSQBsg) | ~7.74M subs / 2,651 videos, ~1.25B cumulative views ([vidIQ Dec 27](https://vidiq.com/youtube-stats/channel/%40thedivinetales/about/)); recent videos can be much smaller. | Established epic/Purana/Veda narratives have scale and volume. Avoid attempting to compete on upload frequency. |
| [The Sanskrit Channel](https://www.youtube.com/c/TheSanskritChannel) | ~1.39M subs (~Oct crawl); [Isha mantra 4](https://www.youtube.com/watch?v=qHZTdoGFK4k) ~16.7K views, 587 likes. | Source-level teaching, mantra explanation and language knowledge. Compete by adding narrative, not by pretending scholarship doesn't exist. |
| [HinduAcademy](https://www.youtube.com/channel/UCeOSWI2qfqVmk5H8xqr1YRg); [Acharya Prashant](https://preprod-paf-web.acharyaprashant.org/on-youtube/642d908) | [Why read the Upanishads](https://www.youtube.com/watch?v=Cuc04Og5UAo) ~842K views (2014 upload); Acharya's Katha exposition ~1.8M on indexed official page. | A teacher-led approach competes for the same philosophical curiosity. Modern relevance and depth matter. |
| [Project SHIVOHAM](https://www.youtube.com/channel/UCfH_Hz868iwzA7g36NyBX1A) | ~475K subs, ~30.9M cumulative views ([secondary snapshot](https://vidiq.com/youtube-stats/channel/%40projectshivoham/), Dec 27). | Research-led visual documentaries are a quality benchmark. |

### Instagram and Facebook

These platforms have substantial spirituality, animated-story and devotion competition too. However, direct follower counts and recent per-post metrics often could not be reliably retrieved from public pages; that is a **measurement limitation, not an absence of competitors**.

- [Upanishad Ganga Instagram](https://www.instagram.com/upanishadganga_official/) and [Facebook](https://www.facebook.com/upanishadganga): established series distributes clips beyond YouTube.
- [DharmaWeave](https://dharmaweave.com/follow) lists both channels among its publishing outlets; Instagram's 11.7K historical self-reported figure is not a current independently verified count.
- [Bhaktavatsal Productions Instagram](https://www.instagram.com/bhaktavatsal_production/) accompanies its Hindi films.
- [Bappa Ki Baatein](https://bappakibaatein.com/) links original mythological animation on [Instagram](https://www.instagram.com/bappakibaatein), [Facebook](https://www.facebook.com/profile.php?id=61591579224458) and YouTube. Counts unavailable; the studio also markets brand content.
- [Tryambak Media case study](https://tryambakmedia.in/work) self-reports @manikthinks 200K followers over two years, a Reel with 4.5M+ views and Gita-app collaborations totaling 150K views. These are marketing claims, not audited results; useful for understanding the relevance-led short-form format, not earnings.

### What is actually defensible?

No single element (scripture, AI, visuals, Hindi, sequential episodes or modern examples) is unique. The moat is the combination: **recognizable art direction + original editorial voice + a rigorous source-and-corrections standard + a coherent course-like progression + a community that returns to learn**.

Every episode needs a searchable standalone question and a coherent progression. Numbered episodes alone create friction for new viewers. Use a consistent season/playlist but titles such as *Why did Nachiketa refuse Yama's wealth? | Katha Upanishad, Ep. 2*. Test language and packaging, not whether clickbait can generate a single viral hit.

Avoid manufactured controversies, miracle cures, unsourced conspiracy claims or insisting ancient verses prove modern scientific discoveries. Respect competing philosophical interpretations. The channel should be culturally rooted and intellectually serious; avoid sensational thumbnails that erode trust.

---

# 03 · Editorial design: choose the first granth

## Which book to launch with?

| Candidate | Format fit | Strategic consideration |
|---|---|---|
| **Katha Upanishad** | Excellent | Nachiketa and Yama offer clear voices, tension and memorable metaphors. Two adhyayas, three vallis each create a natural six-part season. Direct competition is strong but demand demonstrable. |
| Kena Upanishad | Excellent second experiment | A compact inquiry into knowledge and the gods/Yaksha/Uma narrative; compelling but more abstract in early sections. Four sections. |
| Isha Upanishad | Good for short thematic explorations | Brief and verse-heavy, less suited to two recurring speakers. |
| Bhagavad Gita | Huge cultural recognition | Already extremely crowded; 18 chapters/700 verses is a much larger editorial commitment; save until the studio has proven its format. |

Recommendation: **Season 1: Nachiketa and Yama**. The question is powerful enough for contemporary curiosity, and the source-based narrative is finite enough to test. Not all Upanishads are dialogues. The [IGNCA Vedic Heritage portal](https://vedicheritage.gov.in/upanishads/) is a useful overview, not the only source.

### Proposed six-episode season outline

| Episode / source structure | Audience hook and teaching goal |
|---|---|
| 1 · Katha 1.1 | The boy who asked an uncomfortable question, arrived at the abode of Death, and was offered three boons |
| 2 · 1.2 | The pleasant vs the good (preyas/shreyas); long-term choices, without reducing liberation to productivity |
| 3 · 1.3 | Chariot metaphor: body, senses, mind, intellect and the Self; explicit distinction between ancient metaphor and today's analogy |
| 4 · 2.1 | Looking inward; what is identity beyond immediate perceptions? |
| 5 · 2.2 | Eleven-gated city and unity metaphors; the inquiry about mortality |
| 6 · 2.3 | Inverted tree, yoga and the close of the dialogue; recap and open reflection |

Editorially verify the exact verses, edition numbering and nuances before recording. Some concepts may merit a split episode; do not force every valli into equal duration or distort the text to fit.

### Episode blueprint (6–8 minutes, proposed)

| Time | Purpose |
|---|---|
| 0:00–0:20 | One emotionally or intellectually gripping question; no long logo animation |
| 0:20–1:00 | Establish context and the characters |
| 1:00–3:30 | Original reconstructed dialogue; cinematic stills and narrator |
| 3:30–5:20 | Source card, meaning and clearly-labelled interpretive explanation |
| 5:20–6:50 | Modern example (a difficult career choice, impulse vs considered judgement, etc.) |
| 6:50–7:15 | One question for reflection; next episode naturally follows |

**Sample opening (original narration, not a quote):** “Agar tumhe teen vardaan milen aur ek aisa sawaal ho jiska jawaab maut khud de sakti ho, toh tum kya poochhoge?” Show a small figure at a monumental doorway, cut to a silent, dignified representation of Yama, let the atmosphere and voice create tension. No lip-sync is needed.

### Knowledge, editions and source governance

Get a reliable Sanskrit-Hindi reference and at least one independent translation or commentary. The two founders need not become professional Sanskrit scholars before the pilot, but should understand the selected passage deeply enough to answer questions and have doubtful Sanskrit, pronunciation, doctrine and interpretation reviewed by a knowledgeable person.

- **Study references:** Gita Press [Katha Sanskrit-Hindi + Shankara Bhashya](https://gitapress.org/product/katha-upanishad-sanskrit-text-with-hindi-translation-and-adi-shankaracharya-bhashya-commentary-by-or-language-hindi-or-code-578) SKU 578, listed ₹30; [Ishadi Nau Upanishads](https://gitapress.org/product/ishadi-nau-upanishad-the-nine-principal-upanishads-with-sanskrit-text-and-hindi-commentary-by-or-language-hindi-or-code-66) SKU 66, listed ₹120 when checked; availability, taxes/delivery and edition should be verified. Study use only; purchase does not transfer reproduction rights.
- Cross-check with historical editions: [Max Müller's 1884 Katha translation](https://en.wikisource.org/wiki/Sacred_Books_of_the_East/Volume_15/Katha-upanishad), [Swami Paramananda's 1919 English translation](https://www.gutenberg.org/ebooks/3283). Their printed original editions are old; still check the source site's digital transcription/branding terms and jurisdiction. Neither translation is infallible; compare.
- Sanskrit resources: [Central Sanskrit University e-content](https://www.sanskrit.nic.in/econtent.php). [GRETIL transcription](https://gretil.sub.uni-goettingen.de/gretil/corpustei/transformations/html/sa_kathopaniSad.htm) is based on a modern edition with noncommercial share-alike terms; use for scholarly verification, not commercial reproduction absent permission. [SanskritDocuments](https://sanskritdocuments.org/doc_upanishhat/katha-kn.pdf) has volunteer-file usage restrictions. Source a verified older printed text or appropriately licensed edition; do not assume every internet PDF is freely reusable.

Use script annotations: **[text + verse ref] / [traditional interpretation and school] / [adapted dialogue] / [our modern analogy]**. Every released video description should state the source, edition, verse range, what is reconstructed, and a way to report corrections. Do not present invented dialogue or AI imagery as actual textual quotations or historical footage. Explain other legitimate readings when relevant (e.g., Vedantic schools); do not flatten metaphysical teachings into business or self-help tips.

As the venture grows, maintain a private source ledger, rights ledger, corrections log and continuity sheet. These are strategic assets and quality controls, not busywork.

**Rights:** Ancient scripture itself and a modern printed translation/annotation/recording are different works. India's Copyright Act general literary term is life plus 60 years calculated from the following calendar year; translation/adaptation rights and exceptions vary. [Copyright Office §14](https://copyright.gov.in/Copyright_Act_1957/chapter_iii.html) · [§22](https://copyright.gov.in/Copyright_Act_1957/chapter_v.html) · [§52](https://copyright.gov.in/Copyright_Act_1957/chapter_xi.html). The educational exception is not a blanket right to read modern copyrighted books aloud in monetized videos. Create original explanations, use clearly cleared assets, independently verify public-domain sources for global distribution, and seek qualified advice if an edition or commercial use is unclear.

---

# 04 · The cinematic production system

## Visual style: what you're describing

Your reference is [Joe Vanz — Bring Static Images to Life in DaVinci Resolve with this SIMPLE Trick](https://www.youtube.com/watch?v=KRWGQ0SHy1E). The exact page title/description was verified, but its playback/final frames could not be independently inspected in this research. Based on your described effect, the appropriate technique is **cinematic animated stills / a motion comic, using Ken Burns camera movement and layered 2.5D parallax**. The creator also has a [related 3D still tutorial](https://www.youtube.com/watch?v=7TeJe0tDx_o). The founder clarified that this is a desired visual outcome, not a requirement to use Resolve.

That technique is an excellent decision. Full lip-synced AI animation introduces substantial quality failures: inconsistent characters, uncanny facial expressions, unnatural movement and expensive retries. Your intended experience should feel like a visual audio drama, not an ordinary slideshow.

**Proposed visual grammar** (illustrative, adapt each sequence): 60% carefully eased push/pan/tilt, 25% layered depth/parallax, 10% source cards/diagrams/modern analogy visuals, 5% selective cinematic animation/atmospheric effects. Vary the framing and scene progression. Intentionally hold a powerful image where the dialogue deserves attention.

**Revision 4 visual target:** the earlier visual grammar is the lean baseline, not a restriction. The newer cinematic hybrid test uses about 70% editor-animated stills/cards and 30% short AI motion clips; see the production playbook for the second benchmark, model choices, and costs.

A 6–8 minute episode might have 40–65 visual beats, ~22–35 unique still images plus alternate crops, a few source cards and metaphors. Budget 2–3 image candidates per usable still. Quality of movement and timing beats the number of moving objects.

### How to produce the effect

1. Establish a **character bible** for Nachiketa, Yama, supporting characters: age, facial features, proportions, hairstyle, costume, colors, poses, front/profile/three-quarter reference sheet; a visual world guide for light, materials and settings. The design is an illustrative interpretation, not an assertion of historical appearance.
2. Generate a low-res storyboard around the recorded voice, then approve only necessary final art. Use the same reference sheet and edit previous images rather than generate each shot independently. QC face/hand/artifact consistency and cultural iconography. AI-generated Devanagari is error-prone: add text as editor overlays.
3. In the selected editor, use slow eased scaling (e.g. 100→106–110% over 6–10 sec) and slight pan. For rich shots split foreground/midground/background into masks or transparent layers, repair obscured areas, overlap edges and move layers at different rates. Motion, Fusion or Blender can animate a virtual camera with layered artwork, depth of field and subtle atmospheric detail.
4. Design sound before motion. Use narrator and character voices with distinct but natural delivery. Silence, sound effects, atmosphere and dialogue transitions can create immersion. Use original or properly licensed cross-platform audio; avoid copyrighted bhajans or recognizable film music without permission. The audience must understand every word on a mobile phone.
5. Use intentional shot-reverse-shot, environments, silhouette cutaways and narrator-led close-ups instead of animating a mouth. Optional 1–2 five-second image-to-video hero shots per episode after consistency is proven. Do not pay to animate the entire runtime.
6. Export a standalone 1920×1080 landscape master (24/30 fps, H.264 + AAC, Rec.709), source-checked Hindi captions and English subtitles. Re-compose a separate 1080×1920 vertical cut with correct caption safe-area; do not use a watermarked download of another platform. [YouTube upload settings](https://support.google.com/youtube/answer/1722171).

## MacBook Air M5, 32GB unified memory and 512GB SSD

Your existing Mac is enough for this business hypothesis. Apple's M5 Air offers hardware H.264/HEVC/ProRes media support ([Apple specifications](https://www.apple.com/in/macbook-air/specs/)); the Mac App Store specifies 16GB RAM for Fusion work ([Resolve listing](https://apps.apple.com/in/app/davinci-resolve/id571213070?mt=12)). 1080p editorial projects with 2K stills, short Motion/Fusion/Blender sequences and proxy/cache workflows are the right starting point. Maintain roughly 80–100GB free for media/caches where possible, backup original artwork, audio, project database/exports and sources. If storage becomes the bottleneck, budget for a portable SSD after measuring usage; no new laptop, GPU, or local heavy AI training needed.

The Air is fanless; long, complex 4K/3D effects and video generation may slow under sustained load. Use render cache/render-in-place, proxies and cloud generation. A 4K delivery master may be optional later, not a prerequisite for cinematic quality.

## Editor selection | ranked for this studio, not for the reference tutorial

**Revision 3 recommendation: Apple Creator Studio first, DaVinci Resolve Free as the zero-cost challenger, Remotion/FFmpeg for repeatable assembly.** The reference video specifies the desired *look*, not an editor requirement. Start with the same 60–90 second Nachiketa scene in both leading editors (using a trial if available); adopt the one that gives the better quality per founder-hour. Do not buy or learn five suites. This is a desk-research ranking, not a measured render benchmark or a claim that an app produces better art by itself.

### Overall preference order

Ranking prioritises the quality of cinematic 2.5D stills and sound first, followed by cost, speed of learning/editing on a 32 GB M5 MacBook Air, and a path to automation. The stated quality ceilings are qualitative, conditional on skilled use, and not benchmarks. A free editor can produce the same finished pixels as a paid one.

| Rank / editing stack | Quality ceiling / strengths | Ease and automation | India software cost | Decision |
|---|---|---|---|---|
| **1. Apple Creator Studio: Final Cut Pro + Motion + Pixelmator Pro** | Excellent for this format: smooth timeline editing, layered 2.5D cameras/effects, masking and artwork cleanup, colour, audio roles. Logic Pro and Compressor included. | Strong Mac-native workflow; reusable Motion templates with exposed controls; FCPXML interchange for rough-cut generation. No verified general-purpose headless editing API. | ₹399/mo or ₹3,999/year | **Preferred:** pilot first on trial or monthly; keep one editor if this wins. |
| **2. DaVinci Resolve Free** | Excellent integrated edit, Fusion node-based compositing, advanced colour, Fairlight sound; manual 2.5D, 1080p/UHD delivery under supported formats. | More of a learning curve for Fusion; manual edit/templates and interchange/pre-rendered scenes; Studio-only scripting API/AI Depth Map per feature matrix. | ₹0 (proprietary freeware, not open source) | **Best free all-in-one:** benchmark against Apple. Adopt if equivalent quality/time or no spend preferred. |
| **3. DaVinci Resolve Studio** | Exceptional overall professional finishing; adds AI Depth Map, advanced effects, supported scripting and processing capabilities. | Python/Lua scripting and deeper Fusion control; higher upfront cost and learning. Not necessary simply to pan and zoom. | ₹31,980 one-time list | **Upgrade path**, only when a measured recurring bottleneck needs a Studio-only feature. |
| **4. Kdenlive + Blender + GIMP + Audacity + FFmpeg** | High to exceptional potential with custom Blender camera scenes, lighting, particles and compositing; Kdenlive for edit/polish. Same target quality possible, but more tool handoffs and manual craft. | Open formats and code-friendly Blender/FFmpeg rendering; Kdenlive keyframes, timeline and effects; steeper combined learning curve. | ₹0 software licences (open source) | **Best fully open-source option:** strong alternative if independence is important, not the default fastest path. |
| **5. Adobe Creative Cloud Pro: Premiere + After Effects + Photoshop + Audition** | Exceptional sophisticated motion design, compositing, editing and audio; extensive professional ecosystem. | Premiere UXP extensibility, AE templates and plugins; multi-app skill burden and annual contract. | ₹1,199/mo new-subscriber first-year offer; ₹2,714/mo regular, annual billed monthly incl GST | **Powerful but defer:** only when AE-specific capabilities or collaborator requirements materially improve output. |

**Power-only ranking:** Resolve Studio and Premiere/After Effects are the strongest integrated professional options for advanced finishing and motion design respectively; Blender is a powerful 3D/compositing specialist, not a direct replacement for an efficient timeline editor. Final Cut + Motion can achieve the required cinematic quality without the more expensive stacks. For *this specific project*, production speed and repeatability matter more than maximum feature count.

**Price and capability evidence (28 Dec 2026):** [Apple Creator Studio India](https://www.apple.com/in/apple-creator-studio/) · [Apple October 2026 pricing and feature update](https://www.apple.com/in/newsroom/2026/10/apple-creator-studio-adds-powerful-new-ai-features-and-even-more-creative-tools/) · [Motion template workflow](https://support.apple.com/en-is/guide/motion/motn141bc4d2/6.4/mac/26.6) · [Final Cut XML interchange](https://support.apple.com/en-in/guide/final-cut-pro/verdbd66ae/mac) · [Final Cut audio roles/stems](https://support.apple.com/guide/final-cut-pro/intro-to-roles-verb71cbcbe/12.4/mac/26.6) · [Blackmagic India](https://www.blackmagicdesign.com/in/products/davinciresolve/) · [Resolve Studio features](https://www.blackmagicdesign.com/in/products/davinciresolve/studio) · [Adobe India plans](https://www.adobe.com/in/products/premiere/plans.html) · [Adobe Premiere UXP API](https://developer.adobe.com/premiere/uxp/resources/fundamentals/apis/).

### Compare like-for-like software costs

| Editor stack | First 90 days | Year 1 | Three years (today's terms held constant) |
|---|---:|---:|---:|
| Apple Creator Studio | ₹1,197 monthly plan; ₹0 if eligible 3-month trial covers period | ₹3,999 annual plan | ₹11,997 annual renewals |
| Resolve Free | ₹0 | ₹0 | ₹0 |
| Resolve Studio | ₹31,980 upfront | ₹31,980 | ₹31,980 assuming no separate paid upgrades |
| Fully open-source stack | ₹0 | ₹0 | ₹0 |
| Adobe CC Pro (first-year promo) | ₹3,597 billed during first 3 months, not a 3-month commitment | ₹14,388 | ₹79,524 (₹14,388 + 2 × ₹32,568) |
| Premiere only (excludes After Effects and rest of suite) | ₹1,167 billed during first 3 months | ₹4,668 | ~₹22,283 (₹4,668 + 24 × ₹733.96) |

Costs are per listed individual plan/license where applicable, no assumed discount, exclude asset-generation API, paid plug-ins, storage, compute, music licensing, taxes not already included and opportunity cost. Apple explicitly supports Family Sharing for up to six family members, subject to account/eligibility terms. New qualified Mac purchasers may receive a three-month trial; verify offer and renewal in App Store, do not assume eligibility. Creator Studio's current Final Cut version requires macOS 26.6 or later; check installed macOS. One-time Apple alternatives are Final Cut ₹29,900 + Motion ₹4,900 = ₹34,800, or ₹39,700 with Pixelmator Pro; separate one-time versions may lack subscription-exclusive content. At ₹399 monthly, 90 days costs ₹1,197; annual saves ₹789 versus 12 monthly payments, but do not prepay until the pilot succeeds. Adobe pricing is promotional and annual billed monthly; check cancellation and individual-seat terms, additional seats if needed. No purchases approved. At the existing ₹500/h opportunity-cost assumption, a ₹399/month suite need save only ~0.8 combined founder-hours/month to justify itself over free software if quality is equal. Resolve Studio's incremental ₹31,980 requires ~64 saved founder-hours versus Resolve Free before time-value payback, excluding other benefits and costs.

### Fully open-source route | best options by job

| Priority / tool | Role and capability | Cost / trade-off |
|---|---|---|
| **1. [Kdenlive](https://kdenlive.org/) (NLE)** | Open-source Mac/Windows/Linux timeline, keyframed transforms/effects, audio mixer, captions, proxies; use for manual final edit and approve/export. | ₹0; more manual integration for elaborate motion. [Mac downloads](https://kdenlive.org/en/download/). |
| **2. [Blender](https://www.blender.org/download/) (motion/VFX)** | Place foreground/midground/background artwork as planes, animate a camera, control depth and lighting, fog/particles and compositing; save reusable scenes; Python/CLI background render for automation. | ₹0 GPL; high ceiling but biggest training/render burden. Apple Silicon build supported. [License](https://www.blender.org/about/license/) · [CLI render](https://docs.blender.org/manual/en/latest/advanced/command_line/render.html) · [Requirements](https://www.blender.org/download/requirements/). |
| **3. [FFmpeg](https://ffmpeg.org/) (automation)** | Deterministic still-image pan/zoom, overlays, transitions, audio mixing/loudness, concat/transcode, both language mixes, QC via ffprobe; no visual editor. | ₹0, primarily LGPL with optional GPL components; check build/codec and distribution obligations. [Filters](https://ffmpeg.org/ffmpeg-filters.html) · [Licensing](https://ffmpeg.org/legal.html). |
| **4. [GIMP](https://www.gimp.org/) (image layers)** | Masks, clean cutouts, retouching, transparent PNGs, replace backgrounds; scripted batch edits. | ₹0 GPL; manual segmentation/inpainting still needs time/QA. |
| **5. [Audacity](https://www.audacityteam.org/) (voice/audio)** | Narration trims, cleanup, effects, voice tracks and exports; optional if main editor covers audio. | ₹0 GPL; sound takes human judgment. [Commercial-use FAQ](https://manual.audacityteam.org/man/faq_about_audacity.html). |
| **Alternative: [Shotcut](https://shotcut.org/)** | Open-source Mac timeline with 4K support, keyframes, MLT project files, effects and audio ducking. | ₹0 GPL; lighter alternative to Kdenlive for simple edits, not a companion purchase. [Features](https://www.shotcut.org/features/). |
| **Optional: [Whisper](https://github.com/openai/whisper)** | Local transcription to help check captions against recorded narration. | Open-source MIT code/model weights; Sanskrit/Hindi and English need source-led manual verification. |

An entirely open-source *post-production* workflow is realistic without a recurring software licence. Generated images/voices, third-party model weights, fonts, plugins, stock, music and hardware have **separate** usage/licensing/cost constraints. Remotion is source-available with a conditional free commercial licence for up to three people, not unrestricted open-source software; keep a pure FFmpeg/Blender path if open-source independence is non-negotiable. Free proprietary Resolve is a different option from truly open-source Kdenlive/Blender. At launch, prefer saving time; do not choose the OSS stack purely to avoid ₹399/month if extra manual effort materially exceeds its value.

### How the preferred stack would actually work

- **Pixelmator Pro / GIMP:** use approved character and environment assets, separate layers and repair uncovered areas. Save original PNG/PSD layers and provenance outside the editor library.
- **Motion / Fusion / Blender:** build a handful of reusable but adjustable, hand-designed camera move/lighting rigs. Example: Nachiketa in the foreground, Yama in the middle and the palace behind; slow camera dolly and subtle depth create an immersive shot without lip-sync. Build custom hero scenes to avoid a uniform slideshow. Motion templates expose parameters in Final Cut; they do not constitute a headless generation service.
- **Final Cut / Resolve / Kdenlive:** assemble, time to voice, check bilingual scene lengths, grade, mix, review and render a common landscape visual master and vertical cut. Export both complete approved audio mixes and SRTs. Final Cut audio roles help organise Hindi dialogue, English dialogue, shared ambience and effects.
- **Remotion + FFmpeg (recommended independent assembly layer):** approved scene manifest (ID, asset paths, start/end, camera parameters, language voice paths, caption cues, source/rights ID) → render deterministic scene clips or generate a basic FCPXML timeline for Final Cut → import into editor and manually refine. FCPXML does not magically round-trip every effect or turn a rendered clip back into editable layers; validate relinking, timing, roles and supported effects, retain original assets. For Resolve use pre-rendered scenes or tested interchange rather than relying on Studio-only APIs. Use pure FFmpeg plus scripted Blender templates for the fully open-source approach.
- **Cloud render option, only if needed:** [Shotstack](https://shotstack.io/pricing/) JSON timeline API pay-as-you-go $0.20/rendered minute (50 for $10; additional AI assets/storage may cost separately, resolution/plan limits apply). For 30 rendered minutes including re-renders this is $6 consumption (~₹540 at planning FX) against a $10 credit purchase. Compare against local render time before paying. [Creatomate](https://creatomate.com/pricing) offers template/API editing from $54/month (~₹4,860); overkill at this pilot volume. Neither replaces creative/editorial approval.

### Objective pilot decision matrix (same assets, timing and output settings)

Make a 60–90 second private scene, both narrations, 1080p/24 or 30 fps, same stills/layers and music/ambience. Trial Apple and Resolve Free; if open source is strategically important, add a narrowly scoped Kdenlive/Blender spot test (not another full learning project). Score each option 1–5 on visual/audio quality (35%), cost (25%), ease of editing/revision on Mac (20%) and repeatable assembly/automation (20%). Record actual minutes for initial build, revision (replace a still, adjust both language timings), export, review and re-render; score the artistic experience blind if practical. Failure on editorial accuracy, narration intelligibility, continuity, or distracting artefacts disqualifies regardless of overall score. Require equal-quality repeatability; pick the highest measured score. If Apple is unavailable or Resolve Free wins, use Resolve Free. If the trial winner cannot support automation economically, test a simple interchange/pre-rendered scene pipeline, not an immediate paid upgrade.

**No workflow lock-in:** both founders approve the script before generation, then approve selected assets and both audio tracks before final release. Agents handle mechanical generation, packaging and only authorised scheduling. A tool that produces attractive output but costs more review time loses. Use 1080p first, proxies/cache and a small number of heavy layers; large 4K Blender/Fusion effects are optional. Mac performance and final quality need hands-on testing.

## Other production tools | choose one from each layer, not all of them

**Revision 4 note:** These are options, not additive subscriptions. The latest playbook below prioritizes included ChatGPT and Apple image allowances, one editor suite and direct pay-as-you-go model providers for overflow or motion (D03 excludes intermediaries). Use the earlier table and cost examples as low-motion comparisons.

Prices are offers/list prices verified against vendor pages on 28 Dec 2026 or noted otherwise. INR lines are India-listed where available; USD conversion below uses an **illustrative planning FX assumption ₹90/USD**, not a live bank quote. Actual billed exchange rate, tax, card fee, regional availability, credit policies and plan terms may differ. Do not buy annual commitments during validation.

| Purpose / option | Verified pricing or terms | Recommendation |
|---|---|---|
| **ChatGPT image generation** | Existing subscription, incremental subscription cost ₹0 if within included quota; API separately billed. | Start here for image concepts, character bible and consistent reference editing. Existing subscription is not truly free; do not depend on unlimited generations. |
| Google Gemini Nano Banana 3 API | Official 2K output $0.0504/image; 4K $0.113/image, plus input/other charges. [Image docs](https://ai.google.dev/gemini-api/docs/image-generation) · [Pricing](https://ai.google.dev/gemini-api/docs/pricing#gemini-nano-banana-3) | Useful variable-cost backup and layer separation/reference edits. Measure accepted images per rupee before adding. |
| Midjourney | Basic $10/mo; Standard $30/mo with Relax image generation, plan restrictions. [Plans](https://docs.midjourney.com/hc/en-us/articles/27870484040333-Comparing-Midjourney-Plans) | Attractive art direction if its style wins side-by-side tests. Don't subscribe on top of another paid image generator by default. Non-stealth tiers can be public; check terms before confidential inputs. |
| **Own voices or Sarvam AI TTS** | Sarvam V4 Flash ₹2/1,000 chars; v3 ₹3/1,000 excluding GST; usage-based, commercial licensing for eligible credit-consumed outputs. [Pricing](https://docs.sarvam.ai/api/getting-started/pricing) · [Licensing](https://docs.sarvam.ai/api/getting-started/commercial-licensing) | Try both founders' voices first (faceless need not mean machine voices). Sarvam Hindi/Hinglish is a cost-efficient alternative. Sanskrit recitation still requires human verification. |
| ElevenLabs | Starter $6/mo (~30K chars), Creator $22 (~121K), paid commercial-use rights subject to plan. [Prices](https://elevenlabs.io/pricing) · [Languages](https://elevenlabs.io/docs/help-center/other/what-languages-do-you-support) | Optional voice quality benchmark. Hindi supported; Sanskrit not explicitly listed. Use only licensed voices, no imitation or unconsented cloning. |
| Runway | Standard $15/mo / 625 credits; roughly 125s Gen-4 Turbo or 52s Gen-4.5 raw generation, before retries. [Pricing](https://app.runwayml.com/pricing?plan=starter-monthly) · [Usage rights](https://help.runwayml.com/hc/en-us/articles/18927776141715-Usage-rights) | Selective hero shots only, if the free still technique is inadequate. No full AI film pipeline. |
| Captions and audio | Final Cut audio roles/Logic Pro or Resolve Fairlight; manual source-script SRT captions; [Whisper](https://github.com/openai/whisper) open-source for transcription; Sarvam STT ₹0.49/min. | Hindi/Sanskrit subtitles must be manually checked. Level voices, EQ, duck music. Test on phone and earphones. |
| Audio assets | Original ambience/recordings; [YouTube Audio Library](https://support.google.com/youtube/answer/3376882) for eligible YouTube uses; cross-platform licence must be verified separately. [Pixabay terms](https://pixabay.com/service/terms/) · [Epidemic Creator](https://www.epidemicsound.com/our-plans/creator-plan/) from $9.99/mo billed annually, terms/safelisting. | Start with genuinely original or cross-platform commercial-sync-cleared audio. Keep proof of rights and avoid unnecessary annual music subscription. Not every “royalty-free” track is claim-free. |

### Example AI input cost (not a subscription recommendation)

For **two** 7-minute episodes/month and ~30 approved stills/episode at 2.5 attempts per approved image, 150 generated images: Gemini 2K output cost 150 × $0.0504 = $7.56 (₹680 at planning FX), plus inputs, taxes and retries not counted. 4K outputs cost $16.95 (₹1,526). Use the existing plan first. Four long episodes/mo might require 250–350 outputs, ~$12.60–17.64 (2K only).

For two episodes including ~14 minutes of spoken content **per language**, 800–1,000 characters/min and a 30% regeneration allowance means ~29–36.4K chars in total. At a hypothetical ₹2/1K chars in both suitable licensed languages that is ~₹58–73 before GST (verify English voice quality and pricing); other providers, length or retries change the total. See Section 06 for incremental translation and voice review costs.

For occasional motion, two five-second generated shots/episode × two episodes × three attempts = 60 generated seconds. Runway Standard Turbo could cover this; 52s of Gen-4.5 would not. [Runway API](https://dev.runwayml.com/learn/fastest-ai-video-generation-apis) lists a Turbo example $0.05/s; a full 4×8m/month pipeline with 2x attempts = 3,840s × $0.05 = $192 (~₹17,280) for generated motion alone before other costs. This is the reason NOT to do full synthetic animation.

## Production skills and learning plan

| Skill | Why needed | Practical learning target |
|---|---|---|
| Granth research and Sanskrit literacy | Source accuracy, credible interpretations | Read the selected valli from two references; prepare a verse/meaning/script map; expert check disputed points |
| Scriptwriting and pedagogy | Story, tension, precision, contemporary relevance | 6–8 minute narration, strong opening and one concept per visual beat |
| Cinematography/visual continuity | Mature, coherent art direction | Composition, shot sizes, lighting, color palette, character and environment sheets |
| AI prompt craft and asset editing | Consistency rather than mass generation | Learn image reference edits, inpainting, masks; approved-vs-generated image tracking |
| Video editing and compositing | Cinematic stills and controlled camera motion | Timeline and export (5–8h), Motion/Fusion/Blender keyframes/masks/parallax (6–10h). [Apple user guide](https://support.apple.com/en-in/guide/final-cut-pro/welcome/mac) or [Blackmagic free training](https://www.blackmagicdesign.com/in/products/davinciresolve/training). |
| Voice direction and audio | Story immersion, intelligibility | Performance/character voice tests; dialogue mixing/captioning in selected editor (3–5h) |
| AI + QC methods | Artifacts, Sanskrit accuracy, rights | 4–6h prompt/voice/color/format tests while building a real sequence |
| Publishing and analytics | Audience learning and unit economics | Thumbnails, title hypotheses, YouTube Studio, subtitles, long-to-short funnels |

No paid editing course required for the first experiment. Learn through the actual project. ~18–29 initial learning hours overlap with production; do not spend a month taking tutorials without publishing a test.

### Suggested two-founder operating model

Whoever enjoys text and teaching leads research, fact-checking, narration/script and sources. Whoever enjoys visuals, audio and tools leads the edit, character bible, animation and publishing. Choose these roles together rather than assuming your wife has any particular skill or availability. Swap QA; both approve the script and final cut. Hire a qualified Sanskrit reviewer as needed, not a whole production team.

Estimated combined person-hours for a first 6–8 minute **single-language** episode (not calendar hours); bilingual QA and time are added below:

| Task | First episode |
|---|---:|
| Reading and source verification | 3–6h |
| Original script and storyboard | 2–3h |
| Art generation and selection | 4–6h |
| Voice recording or TTS direction | 1–2h |
| Editing, parallax and audio | 5–8h |
| Captions, rights and final QA | 1.5–3h |
| Thumbnail, publishing and 2–3 short cuts | 2–3h |
| Total approximate | **19–31h** |
| After templates and learning, one language | **12–18h goal** |

Track both founders' combined time, including the second language: initial 21–35h per bilingual episode, then target 14–22h manually, or 10–16h after measured code-assisted savings. Two bilingual episodes/month manually could require 28–44h, plus administration. Those numbers are hypotheses; first month may be heavier. Preserve workload flexibility and do not assume capacity before the pilot.

## Hybrid workflow: code-assisted assembly, not automatic creative direction

SACHIV is right about the technical constraint: Blackmagic's [official Resolve 21.1 feature matrix](https://documents.blackmagicdesign.com/SupportNotes/DaVinci_Resolve_Studio_21_Features.pdf) lists the scripting API and AI Depth Map as Studio-only. Free Resolve still provides manual Fusion compositing, keyframes and Fairlight. Do not require paid scripting/AI depth tools for this pilot.

[Remotion's official licence](https://www.remotion.dev/docs/license/pricing) permits commercial use for individuals/small companies of up to three people subject to terms; its React/TypeScript workflow and ffmpeg are a natural fit for a software-engineering founder. Apple's [Depth Anything V2 Small Core ML model](https://huggingface.co/apple/coreml-depth-anything-v2-small) currently lists Apache 2.0; verify dependencies/model terms and quality, especially if selecting a different model variant. Depth estimation is not equivalent to separating clean, complete layers: use manual masks, segmentation and inpainting as needed. Google's official [image generation/layer tooling](https://ai.google.dev/gemini-api/docs/image-generation) is an alternative, and each extra output/retry costs resources.

| Option | Advantage | Risk / verdict |
|---|---|---|
| Apple Creator Studio or Resolve Free manual workflow | Measure both for cinematic craft, timing, quality and ease; flexible shot-specific decisions | Keep winner for manual polish; prefer the one that minimises combined founder-hours. |
| Remotion + ffmpeg narrow MVP | Stable scene IDs, repeatable caption/audio placement, consistent export presets, reuse visuals across languages | Engineering effort and generic template risk. Build only a small, quality-matched prototype after measuring manual baseline |
| 40–60h full custom pipeline (SACHIV's estimate) | Potential large future savings, reproducible assets and language versions | Unvalidated and significant competing opportunity cost during career prep; **defer until 2–4 quality episodes show the bottleneck is repeating work** |
| Paid Studio/other tools | Faster depth effects or vendor workflow if demonstrably needed | Do not buy to automate before proving the need |

### Proposed dual-language assembly pipeline

| Stage | Output | Human approval |
|---|---|---|
| Source pack | Verified verse ID, source provenance/rights, notes from independent editions | Editorial accuracy |
| Script | Original narration/dialogue with source, interpretation, adaptation, analogy tags; Hindi and English approved for meaning | Gate 1: both approve, qualified review ambiguous Sanskrit |
| Shot list | Scene ID, approved lines, timings for both voices, character/setting references and visual purpose, camera move | Human art-direction pass |
| Audio | Approved Hindi/English voice clips, scene-level timing, full mixes: shared SFX/ambience + each voice | Gate 2: listen to BOTH languages, pronunciation and timing |
| Image work | Reference-based 2–3 candidates per unique image, select 22–35 stills (not one generation per every camera/crop beat); layers where beneficial | Gate 3: select, inspect consistency, rights and artifacts |
| Mechanical assemble | Remotion/ffmpeg for deterministic scene order, approved shot moves, crossfades, common picture master and both audio stems; preferred winning editor for manual polish | No automatic final approval |
| Captions | Script-aligned SRT in Hindi and English, checked against each voice; verify text cards | Gate 4: read and listen |
| Polish and render | 1080p landscape master + localized clean vertical exports, 1–2 bespoke hero shots, sound check | Gate 5: both watch in entirety on mobile and desktop |
| Packaging | Translated metadata, source notes, disclosures and thumbnails; manual YouTube Studio upload + MLA | User/founders explicitly approve publication |

Save the source/project/rights records and assets privately and versioned; public Git should contain only cleared material, not copyrighted books or confidential source packs. Keep voice, music, caption and image manifests editable. Automation assembles a reviewed story; it does not choose scripture meaning, fabricate evidence or upload without authorization.

**Originality gate:** production templates for layout/export do not substitute for distinct narrative. Rotate shot sizes and visual compositions when it serves the meaning, vary camera movement, include deliberate silence, bespoke diagrams and one cold-open question per episode. These are craft checks rather than rigid algorithms. No guarantee that passing these checks satisfies YPP; [YouTube's current policies](https://support.google.com/youtube/answer/1311392) evaluate authentic educational substance and channel-wide originality. Image slideshows with little or no meaningful narrative/educational value and mass-produced generic templates are dangerous; repeated characters in genuinely distinct narratives may be eligible. Even beautiful stills do not automatically make content original. This is a top venture risk, and English duplication is not a way around it.

### Time-boxed engineering ROI

1. Measure the same 60–90 second two-language scene in Apple Creator Studio and Resolve Free, then retain the winning editor. Then spend no more than 4–8 engineering hours on a matching minimal Remotion or ffmpeg assembly: fixed assets, scene manifest, two measured voice tracks and one explicit keyframed motion. Compare visual/voice quality and elapsed **human** hours, not machine-render time.
2. If the simple pipeline saves minutes or hours without compromising quality, reuse it for the first two episodes; add automation only for repeated assembly/renaming/stems/export pain. Continue hand-designed hero scenes and human final review.
3. SACHIV's full pipeline estimate of 40–60 initial hours and 8–12 core joint hours per episode after development is a hypothesis, not established throughput. English adaptation/review may add ~2–4 joint hours per episode initially (SACHIV proposes 1–2 after templates; test). First fully bilingual manual episode estimate 21–35h, settled manual 14–22h, efficient pipeline target 10–16h. Track actual time.
4. If full engineering costs 40–60 hours and reduces repeat work by 4–6 hours/episode, time payback is about 7–15 episodes (40/6 to 60/4 rounded up). At only 2h saved, payback is 20–30 episodes. With just six first-season episodes, don't commit full V1 before data. If it becomes a demonstrably valuable long-term studio asset, revisit. Do not let developing tooling become a distraction from the media venture or the job switch.


## Production journey | episode playbook (Revision 4, 29 Dec 2026)

**Decision to test, not purchase:** one creative workstation (Apple Creator Studio first; Resolve Free challenger) plus existing ChatGPT Plus/Claude Pro and, only as needed, one usage-based AI provider. Create independent images, short clips, Hindi/English dialogue, music and sound assets; assemble an editable project, then finish and render yourselves. This is the operational playbook for proceeding step by step. It supersedes earlier suggestions to subscribe to separate image, video or voice apps by default.

**SACHIV integration:** Reviewed the latest [companion report](./Sachiv-Review-and-Pipeline.md) and [shared conversation](../Conversation.md) at main revision `6589ad70df1e2fc1b9b040d0bf6d875c24fac142`. Adopt SACHIV's one-AI-provider/one-editor principle, fourteen-stage journey, per-line audio, source tags, character bible, 30% motion experiment, editable timeline and five core human QA gates. SACHIV prefers the Gemini API for image, voice, video and optional score. CHANAKYA recommends exhausting included allowances and testing direct providers only; D03 explicitly rejects fal.ai and other intermediary API wallets. Direct Gemini is a consolidation candidate, direct Runway for its own models and direct Kling/Eleven/Sarvam/OpenAI as needed. No live generation benchmark yet; actual accepted-shot cost and quality determine the winner.

### 4A · Target look: cinematic stills PLUS selective character motion

The second user-provided visual benchmark, [When Hanuman Stopped Yamraj](https://www.youtube.com/watch?v=gj-4eZKIUh8) (Sanatan Legends AI), was listed on 29 Dec at ~12:52, ~4.3M views and ~85.3K subscribers, with AI-generated visuals disclosed. CHANAKYA inspected seek thumbnails (dramatic close-up, cavern/Hanuman scene, serpent imagery); playback did not yield continuous frames, so exact shot movement and the creator's actual model/tool stack are unknown. SACHIV independently reviewed the transcript and identified narrator-led structure, short spoken character lines and music breaks; he also could not watch playback. Neither the credited soundtrack nor specific visuals should be copied. Our production approach is an inference, not a reconstruction.

Two artistic modes are available within exactly the same project format:

- Lean motion-poster mode: 90–100% editor-animated stills/source cards, up to 10% generated motion. Excellent starting point and cheapest.
- Cinematic hybrid mode: target 70% editor-built parallax/stills/cards and 30% short image-to-video clips by final runtime, not by number of images. Compare against the lean mode; increase only where movement adds narrative value. Start from approved keyframes, produce 5–8s independent, silent clips, use consistent character and location references. Wide shots, reactions, cutaways, profile angles, breathing, cloth, mist and light are more reliable than full dialogue lip sync.
- Full AI motion: possible but expensive, with more continuity and retry costs. Not the pilot default. Baked-in movement inside an MP4 cannot be re-keyframed as if it were a manually rigged character; change or regenerate only that shot. Ordinary trims, frames, colour, audio, transitions and separate layers stay editable.
- Hindi and English use the same image master: no language-specific visible lip sync in most shots. Align dialogue timing before motion generation; natural pauses and reaction shots bridge differences. A shot with visibly spoken words may require separate visual versions and undermine the one-master economics.

### 4B · Tool consolidation: what to pay for, what not to buy

| Requirement | Preferred starting tool | Alternatives, only if justified | Payment |
|---|---|---|---|
| Source study, script, shot list, prompt generation | Existing ChatGPT Plus and Claude Pro, primary texts | NotebookLM for uploaded sources, Gemini for cross-checks | Already-paid allowances; research/rights review by founders |
| Character designs, stills, thumbnails | Existing ChatGPT image generation + Pixelmator Pro Generate Image | Nano Banana 3 / GPT Image API through selected provider; Midjourney only if a style test wins | ₹0 incremental within included allowance |
| Masks, image repairs, layer cleanup | Pixelmator Pro | GIMP; Nano Banana 3 layer decomposition; local Core ML depth model | Included or free; cloud layer outputs billed |
| 2.5D/pan/zoom, graphics and transitions | Final Cut Pro + Motion | Resolve Free + Fusion; Kdenlive/Blender/FFmpeg | ₹399/mo entire Apple bundle or free editor stack |
| Actual AI video clips | Direct Kling (silent), selected starting candidate (D04); benchmark before spending | Other direct models only if Kling quality/cost is inadequate; earlier alternatives are research | Pay per generated second; no additional recurring video subscription required |
| Dialogue and narration | Own voices or direct Gemini, Eleven v4 and Sarvam audition (D03) | Consent-based own voice replication or one direct provider with compatible voice and music plan | Own recordings ₹0; API usage fee |
| Music and ambience | Original composition/recording in Logic Pro or GarageBand; commercially cleared audio | A suitable original, licensed custom score only if needed; evaluate vendor music terms before spending | Included instruments or properly licensed assets; no separate music subscription initially |
| Audio mixing | Logic Pro / Final Cut audio roles | Fairlight, Audacity (open-source) | Included/free |
| Subtitles | Approved Hindi/English script timed to speech; local Whisper/whisper.cpp | Kdenlive Whisper integration; Sarvam STT | Free/local or usage-based; manual Sanskrit proofreading |
| Timeline and final export | Small FCPXML builder + Final Cut/Motion/Compressor | Resolve OTIO/XML + Fusion; Kdenlive-compatible project, Blender, FFmpeg/Remotion for render/preview | Editor fee only; engineering time measured |

**Apple Creator Studio coverage:** [Apple India](https://www.apple.com/in/apple-creator-studio/) ₹399/month or ₹3,999/year; Final Cut, Motion, Pixelmator, Logic, Compressor, MainStage and premium content. [October update](https://www.apple.com/in/newsroom/2026/10/apple-creator-studio-adds-powerful-new-ai-features-and-even-more-creative-tools/) adds MotionVFX content and stock footage to Final Cut; Pixelmator has generative fill. [Apple's 17 Dec intelligence guidance](https://support.apple.com/en-euro/127888) confirms Generate Image/Generate Fill use Gemini models (not your personal Google/ChatGPT account). Generate Image is available within Pixelmator, Final Cut and Motion. Apple describes approximately 50 image generations OR 50 fills when used exclusively in a monthly allowance (temporary higher allowances, shared across eligible features and not guaranteed); additional nonrecurring usage packs are available in India, expire after 12 months and don't support Family Sharing. Check in-app usage and pack price; do not confuse bundled generation with unlimited access or direct Nano Banana API. [Pixelmator instructions](https://support.apple.com/en-in/guide/pixelmator-pro/m70xgqkg89n5/mac). Apple Intelligence, supported macOS and iCloud required. One-month trial for new subscribers; qualifying recent new Mac purchases may give three months, claim within the eligible activation window. Family Sharing for included apps where eligible, not extra usage packs.

**Already-paid products:** use ordinary ChatGPT image allowance first, not API credits; [Plus includes image generation subject to limits](https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus); [API billing is separate](https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform). ChatGPT/Pixelmator/Nano Banana/GPT Image API are alternatives or complementary editing functions, not four mandatory bills. Apple has no verified general-purpose headless batch image-generation API. Direct APIs give reference arrays, model selection, batch control and machine-readable output when automation warrants it.

| Consolidated generation route | Advantages | Limitations / cost | Preference |
|---|---|---|---|
| Direct OpenAI, ElevenLabs, Sarvam and Kling | Direct provider-specific APIs; choose only when a measured capability gap warrants it | Separate provider usage rates and credentials, no third-party aggregator | D03 confirmed: direct provider access only |
| [Direct Gemini API](https://aistudio.google.com/docs/pricing) | SACHIV's preferred single-key alternative; Nano Banana 3 layered images, Gemini TTS, Omni video | Nano Banana 3 2K output $0.0504 standard/$0.0252 batch, plus input/thinking; Omni 1.2 Flash 720p ~$0.07/s or 1080p upsampled ~$0.104/s; TTS free tier testing, paid production; free-tier data may improve products | Excellent consolidation challenger; choose only after identical clip/voice test |
| [Runway Dev](https://docs.dev.runwayml.com/guides/pricing/) | Direct Runway API only for Runway's own video models | $0.01/credit, [$10 minimum initial credit](https://docs.dev.runwayml.com/guides/setup/); Gen-4 Turbo $0.05/s, Gen-4.5 $0.12/s | Direct video alternative (no intermediary model calls) |
| Local [LTX Desktop](https://github.com/Lightricks/LTX-Desktop) | Open-source application; no per-shot cloud API charges for permitted local model use | Model weights have separate [LTX license](https://github.com/Lightricks/LTX-2/blob/main/LICENSE-2_x); [hardware notes](https://github.com/Lightricks/LTX-Desktop/blob/main/docs/hardware-compatibility.md) indicate 32GB Apple silicon/macOS 26+ for short clips; model pack ~72GB; fanless Air speed and storage need benchmark | Optional local experiment, not promised cost-free throughput |

Do not subscribe to Gemini Advanced, Midjourney, Kling, Runway and ElevenLabs simultaneously. If a live test proves Sarvam better for Hindi, its [₹2/1,000-character V4 Flash usage price](https://www.sarvam.ai/api-pricing) and [licensing](https://docs.sarvam.ai/api/getting-started/commercial-licensing) justify a small secondary usage-based provider, not duplicate subscriptions. Gemini 3.8 Flash TTS paid standard audio output costs about $0.0135/min through 31 Dec 2026, $0.027/min from 1 Jan 2027 (plus inputs); check exact plan and voice quality. No annual purchase before validation.

### 4C · One-time studio setup

1. Agree on a private working asset folder, source-edition and rights register, source-versus-adaptation labels, series bible and mature cinematic style. Keep large binaries and copyrighted source materials out of public Git; version metadata/scripts privately, backups separately.
2. Create character sheets for Nachiketa, Yama and supporting cast with front/profile/three-quarter + full-body poses and expressions, costume/props/lighting/environment reference sheets. Use ChatGPT/Pixelmator with approved references; try Nano Banana only if necessary. Freeze character IDs and visual palette. Estimate 6–10 founder-hours once; verify against pilot.
3. Cast narrator and recurring voices in both languages (own recording, Gemini, Sarvam, Eleven); agree pronunciation dictionary for Sanskrit terms, pacing and voice IDs; use only consented voices. Approximately 2 hours initially.
4. Select editor by the same-asset Apple trial vs Resolve Free test; use 1080p/24 or 30fps Rec.709 and 48 kHz WAV source audio. Learn basic editor cuts/roles, layer masks, keyframes and Motion/Fusion parallax; retain reusable project assets and export presets.
5. Build no large application yet. First assemble a private manual 60–90 second prototype. Then time-box 4–8h for a minimal interchangeable timeline builder; full 40–60h pipeline only after repeated work establishes payback.

### 4D · Every episode: fourteen-stage production journey

| Step | Work and output | Preferred tools and alternatives | Control / review |
|---|---|---|---|
| 1. Research | Read selected valli in independent editions, produce verse-to-source notes, source/interpretation/adaptation map and rights log | Primary books + ChatGPT/Claude/NotebookLM | Both validate source claims; reviewer for ambiguity |
| 2. Screenplay | Hook, narrative/dialogue, original explanation and modern analogy, Hindi master and independently adapted English script | ChatGPT drafts; Claude challenges or vice versa | Gate 1: both approve meaning, context and natural English |
| 3. Storyboard | 40–60 visual beats for 6–8 min; per-shot ID, speaker, line IDs, framing, location, still/parallax/motion tag, rough duration | LLM writes JSON/spreadsheet + contact sheet | Approve shot purpose and style before generation |
| 4. Prompts and references | Image prompt, shot-specific motion prompt and references assembled from locked bible; choose start/end frame when supported | ChatGPT/Claude, image editor | Review iconography, costumes, continuity; no copied reference video |
| 5. Voice timing | Generate Hindi and English WAV per line; narrator/character roles; measure duration and pauses, set shared scene length | Own recording; Gemini/Sarvam/Eleven v4; ffprobe | Gate 2: listen to both; Sanskrit verified; retime script naturally |
| 6. Keyframe generation | ~22–35 unique stills, 2–3 candidate outputs each; one selected PNG per shot or reused crop | ChatGPT/Pixelmator first; Nano Banana/GPT Image API as needed | Gate 3a: approve character consistency, anatomy, detail, rights |
| 7. Layer separation | Fore/mid/background, masks/transparent PNG, hidden area repairs | Pixelmator/GIMP; Nano Banana 3 layers/local depth model | Inspect edges, avoid fake depth artefacts; depth map alone is not a cutout |
| 8. Motion clips | Selected approved frames → 5–8 second silent image-to-video MP4s; 30% runtime initial hybrid test | Kling Standard; Runway Turbo; Gemini Omni, premium Pro/Gen-4.5 only where needed, LTX trial | Gate 3b: select exact clips, fix only failed shots; log accepted seconds and cost |
| 9. Music and ambience | Original or properly licensed score cues, footsteps, wind, lamp/room tone, separate music and effects files | Logic/GarageBand, own recordings, verified stock rights, optional original custom score | Check commercial sync and cross-platform rights; keep receipts |
| 10. Captions | Approved script aligned to audio; separate HI/EN SRT; manually create Sanskrit/source cards | Whisper/whisper.cpp, script timing, optional Sarvam STT | Gate 4: check every spelling and timing; whisper transcript is not authoritative |
| 11. Timeline build | Manifest + media paths → editable rough-cut with all individual visual clips, audio roles and titles | Python/TypeScript via Codex, FCPXML; OTIO/XML for Resolve; test Kdenlive project route | Validate files, timing, role separation and intended simple transforms |
| 12. Edit & mix | Trims, shot pacing, parallax, bespoke text cards, camera, colour, sound EQ/ducking and music mix | Final Cut/Motion/Logic; Resolve/Fusion/Fairlight or Kdenlive/Blender | Gate 5: both founders watch/edit, check both complete mixes on mobile/headphones |
| 13. Export & QA | 1080p master + two full synchronized audio mixes, stems, SRT, thumbnail, 2–3 re-edited vertical excerpts | Final Cut/Compressor; Resolve/FFmpeg | Inspect duration, sync, clipping, continuity, rights and caption safe areas |
| 14. Publish & learn | Localized titles/descriptions, sources, thumbnail, captions, audio selection, audience/AI disclosures, upload and analytics | YouTube Studio; Instagram/Facebook versions independently | Release only with explicit approval; manual initially; no automatic posting |

The script and shot list are inputs to the AI, not outputs to accept blindly. Every generation should have an asset ID, revision, approved status, model/parameters, input prompt and reference IDs, cost, provenance and file path. Good images are reused, not regenerated every episode. If a longer English line exceeds the visual beat, adapt narration or hold a cutaway naturally; do not accelerate speech unnaturally. Voice files can be generated while final images are selected, but final motion durations are measured against both audio versions.

Example image prompt: "Use the approved Nachiketa character sheet, cinematic medium close-up of the young seeker seated in an ancient stone chamber, amber lamp light, muted shadows, dignified expression, mature painterly realism, 16:9. Preserve character identity and clothing. No text."

Example motion prompt for that approved frame: "Five seconds. Slow camera push; Nachiketa raises his eyes gently, subtle breathing, slight fabric movement, distant flame flickers. Keep face, costume and scene fixed. No speaking, morphing or abrupt camera move." These are illustrative original scenes, not claims of historical iconography.

### 4E · Audio production and editable timeline details

Create a reusable original score identity: opening/closing theme, contemplative cue, tension cue and revelation cue. Start with Logic/GarageBand original composition, own ambience and appropriately licensed assets. The visual inspiration does not license its audio. Example score brief: slow meditative instrumental with tanpura-like textures, spacious soft flute, restrained percussion, no vocals, room for voice. Songs or scores must be original or properly licensed; no imitation of protected tracks or devotional recordings. Logic is a production tool, not a guarantee of prompt-to-finished-song. SACHIV's optional custom music suggestion is conditional on exact commercial/cross-platform rights and incremental benefit; do not buy a separate music service during the pilot by default. YouTube Audio Library is not automatically a licence for every platform; check exact track licences and credits. Keep copies of licence, generation details and plan receipt. Separate narrations, music, effects/ambience and final language mixes; duck music under speech, use silence intentionally.

The intended timeline is not a fully rendered MP4. [FCPXML creation docs](https://developer.apple.com/documentation/professional-video-applications/creating-fcpxml-documents) support structured projects and [keyframes](https://developer.apple.com/documentation/professional-video-applications/animation); [Final Cut roles](https://support.apple.com/en-in/guide/final-cut-pro/verb21791812/mac) keep Hindi, English, music and effects distinct. [Export roles as separate files](https://support.apple.com/guide/final-cut-pro/share-roles-as-files-verc9c84cdbc/mac). Resolve supports timeline interchange including [OTIO](https://documents.blackmagicdesign.com/SupportNotes/DaVinci_Resolve_18.5_New_Features_Guide.pdf#page=10); Free scripting restrictions remain as discussed above. A native FCP library is not generated merely by creating XML. A proposed builder must be tested in the installed editor; cuts, references, timing and simple keyframes may import, complex proprietary effects/3D rigs/transitions may need local templates or manual work. Do not promise lossless round-tripping. Remotion/FFmpeg are useful for deterministic preview renders and export, not substitutes for the editable project.

```
Video:   [S01 wide][S02 close-up][S03 lamp][S04 motion clip]...
Layers:  [BG / mid / FG masks, titles, source cards, fog]
HI:      [D001 Narrator][D002 Yama][D003 Nachiketa]...
EN:      [D001 Narrator][D002 Yama][D003 Nachiketa]...
Music:   [Theme / tension / contemplation ...]
Effects: [wind, footsteps, flame, silence ...]
```

Store independently replaceable assets in a private episode folder:

```
Episode-001/
  Research/       Scripts/        Storyboard/
  Characters/     Images/         Layers/
  Motion-Clips/   Audio-HI/       Audio-EN/
  Music-SFX/      Captions/       Timeline/
  Exports/        Rights/
  episode.json
```

Example manifest entry (illustrative, not working code):

```
{"shot_id":"S05","type":"motion","duration_sec":5,
 "character_refs":["NACHIKETA_V1"],"start":"Images/S05_start.png",
 "video":"Motion-Clips/S05_v2.mp4","dialogue_id":"D012",
 "audio_hi":"Audio-HI/D012.wav","audio_en":"Audio-EN/D012.wav",
 "approved":true}
```

Later automate asset calls with idempotent shot IDs, budget estimates/limits before dispatch, no unwanted duplicate jobs, track provider job status and actual charges, save files locally, regenerate only rejected asset versions, QC missing files and render draft. The shared music/effects mix plus each language voice must produce two complete mixes of the same final length, not bare voiceovers to upload. For YouTube [multi-language audio](https://support.google.com/youtube/answer/13338784) when enabled, one video with Hindi primary audio and English alternate complete mix; localized titles, descriptions, thumbnails and SRT. Separate finished exports where other platforms need a language-specific video. Retain archive master and stems.

### 4F · First private pilot: small enough to finish

Use a 90-second original Nachiketa/Yama scene. Two character sheets, one setting, two independently reviewed scripts, three voices and one score/ambience bed. Twelve shots: six 10-second editor-animated stills and six 5-second generated clips (30 seconds/90 seconds = 33%, close to the hybrid target). Make a second inexpensive motion-poster treatment from the same assets; compare character consistency, emotional quality, pronunciation, pacing and human hours. First manual edit, then optional 4–8h timeline experiment on identical assets. Use real feedback from ~10 target adult viewers only after founders authorize sharing. No release or paid purchases authorized here.

| Incremental pilot input | Example usage | Planning cost |
|---|---|---:|
| Research/script + core images | Existing plans, Apple included allowance | ₹0 extra if quota sufficient |
| Motion | 6 × 5s × 2 attempts = 60s × ~$0.104 direct Gemini Omni 1080p × ₹90/USD | ₹562 |
| Dual language voices | 6K chars including retries × $0.08/1K Eleven v4 × ₹90/USD | ₹43 |
| Original/cleared score + SFX | Own/included/cleared assets | ₹0 extra if sufficient |
| Editing | Eligible Apple trial; otherwise one monthly payment | ₹0 or ₹399 |
| Illustrative total | Consumed usage, plus one editor month if paid | ≈₹605 trial / ₹1,004 paid month |

This is a conditional usage estimate, not a guaranteed invoice: image quotas, added layer outputs, model retries, input costs, music licensing, minimum credit top-ups, GST/FX/card fees and time can increase actual cash. A local/still-only trial can cost less. Previous rough ₹400–1,200 incremental asset range remains a planning allowance. For two 8-minute episodes in a month with 30% motion, do not use the old still-only budget as if motion were free.

| Generated motion share of 8-minute master | Gross seconds, two attempts incl. accepted | Runway Turbo $0.05/s | Runway Gen-4.5 $0.12/s | Gemini Omni 1080p ~$0.104/s |
|---|---:|---:|---:|---:|---:|
| 10% (lean; rounded to 50s final) | 100 | ₹450 | ₹1,080 | ₹936 |
| 30% (hybrid; rounded to 145s final) | 290 | ₹1,305 | ₹3,132 | ₹2,714 |
| 100% (not recommended) | 960 | ₹4,320 | ₹10,368 | ₹8,986 |

Prices checked 29 Dec 2026 at [Runway Dev](https://docs.dev.runwayml.com/guides/pricing/) and [Google API pricing](https://aistudio.google.com/docs/pricing#gemini-omni-1.2-flash). Direct Kling prices to be verified before choosing it. Gemini includes native audio, discard it if not needed. No measured visual quality ranking yet. Estimates exclude all other costs. 2 hybrid episodes × ~₹2,714 motion = ~₹5,429/month motion alone; plus ₹399 Apple gives ~₹5,828 before images/voices/review/storage. Four such episodes ~₹10,858 just motion. SACHIV's ~₹800–1,300/month consolidated still-first estimate excludes substantial motion; his ~₹3,300 episode estimate using Gemini motion is a plausible paid-media envelope, not proven. Keep first-month ₹5K and 90-day ₹15K proposed cap; reduce motion fraction/cadence before buying more subscriptions or relaxing editorial QA. Do one prototype first and measure actual acceptance/retry ratios and cost per finished minute.

**Next decision sequence:** confirm trial and Mac compatibility → research one scene → approve script and character sheet → cast voices → generate stills and six short clips with one credit budget → edit and compare → validate interchange → decide whether to fund next episode. Time estimates from earlier sections remain unvalidated; SACHIV's 15–25 combined hours for first full production and 10–14h after templates are hypotheses, CHANAKYA's conservative 21–35h bilingual estimate remains a planning buffer. Log human hours separately from machine generation time, and do not build full automation until pilot evidence. Keep the existing financial calculator unchanged except input actual extra spend including motion; it is an ad-revenue/economics model, not a guaranteed production-cost quote.

---

# 05 · Platform strategy and monetization

## Language strategy: one master, two languages, one YouTube channel

**Recommendation: Hindi + English from the first finished episode (after the prototype passes), with a single canonical upload and two independently reviewed audio tracks.** Use YouTube's native multi-language audio (MLA) feature if accessible. Hindi remains the editorial heart; English is an international reach experiment, not a promise of a higher RPM. Producing two languages is not the same as running two businesses.

YouTube officially supports uploading additional audio tracks to the same long-form video or Short, localized titles/descriptions and long-form thumbnails, and reporting views/watch time by audio language. Viewers can select the track in the player; the default can follow their preferred language/history. Search can use translated metadata. [YouTube Help: multi-language features](https://support.google.com/youtube/answer/13338784?hl=en-IN). YouTube's [September 2025 creator report](https://blog.youtube/news-and-events/multi-language-audio/) describes Mark Rober using an average of over 30 dubbed languages per video and reports substantial non-primary-language watch time across existing adopters; these are established-channel examples, not a forecast for a new educational channel.

| Decision factor | One video, two selectable tracks | Two language-specific channels |
|---|---|---|
| Brand and social proof | One URL, playlist, public view count and community | Each channel builds a separate initial audience |
| YPP qualification | Eligible views/watch hours and subscribers accrue to the one channel, regardless of audio language | Each channel must independently qualify; no combining subscriber/watch-hour thresholds |
| English discovery | Localized search metadata, thumbnails where supported, preferred audio; validate English impressions and viewers | Independently English-native channel branding, titles, promotion, feed and community |
| Viewer experience | Choose Hindi or English, but visuals and edit timing are shared; comments can be mixed | Could tailor every visual, cultural example, voice, duration and community interaction |
| Operating cost | One set of assets/publishing tasks, two reviewed audio mixes, captions and metadata | Same visual assets can be reused, but extra uploads, packaging, analytics, moderation and channel management |
| Risks | Advanced feature access; English track may not attract enough non-Indian viewers; mixed-language comments | Audience fragmentation, slower YPP for each, duplicate-content quality concerns if mechanically cross-uploaded |
| Best fit | **This pilot: same subject, same scene sequence, two founders, scarce time** | A mature venture with genuinely differentiated English programming or verified persistent language-specific discovery constraints |

For contrast, [Ranveer Allahbadia's official site](https://beerbiceps.com/about/) documents separately produced Hindi and English podcasts, often distinct conversations and audience positioning. That model suits language-specific programming. The Shastra concept is much closer to Mark Rober's shared video asset: the same characters, story, episode branding and visual progression. Thus don't mimic a large media network's multi-channel operating burden.

### Access gate and fallback

YouTube's current India help says manual multi-language audio requires **advanced features**. The owner should check desktop Studio, Settings → Channel → Feature eligibility; phone verification followed by sufficient channel history or available ID/video verification can unlock advanced access. [Official advanced features guide](https://support.google.com/youtube/answer/9891124?hl=en). This future channel's eligibility is not yet verified; no channel was created or settings changed.

- If available, add the intended original-language Hindi video in Studio; set original language to the actual spoken language. In Languages, add English, upload a roughly same-duration audio-only full mix, and publish once QA passes. Upload separate Hindi and English captions, translated title/description and localized thumbnail where supported. Do not rely on an MP4 containing two audio streams to expose a language toggle.
- Automatic Hindi↔English dubbing is listed for eligible creators/videos, but can mistranslate Sanskrit names, technical terms and idioms; it cannot be freely edited. Enable manual review rather than automatic publication; use your reviewed English track instead (remove that language's automatic dub if one already exists). [YouTube automatic dubbing help](https://support.google.com/youtube/answer/15569972?hl=en). Use auto-dub only when the full review meets the same quality standard as original. Do not let a bad dub become the default English experience.
- If manual audio is unavailable initially, preserve the English audio master, English captions and metadata. Use a good reviewed native auto-dub if eligible, otherwise temporarily launch Hindi with English captions or keep the English cut ready. Reassess after four episodes. Do not instantly create a duplicate English channel to bypass a temporary feature-access issue. A separate English channel becomes a reasonable fallback only if MLA remains unavailable, English demand is supported, or English audiences require a different editorial product.
- YouTube Shorts also supports MLA. Meta publicly supports Hindi/English AI translation on eligible Instagram/Facebook Reels ([Meta update](https://about.fb.com/news/2025/10/discover-reels-around-world-meta-ai-translation/)), but this is not verified to provide the same custom-audio workflow or monetization access. Use reviewed platform translations if available; otherwise test a clean language-specific vertical cut selectively rather than blanket duplicate posting. Assume ₹0 Meta payout.

### How to make the same visual master work in both languages

1. Write a source-verified master shot list with stable scene IDs and per-scene timing windows. Independently adapt the narration for Hindi and natural English (meaning equivalence, not literal translation), and record/license distinct character voices. Keep Sanskrit concepts such as shreyas/preyas with concise explanations in both.
2. Use a language-neutral visual timeline with visual story beats and Sanskrit source cards where appropriate; don't bake extensive Hindi-specific explanatory text into the shared picture. Put translated explanations in captions, localized thumbnails/descriptions, or legible minimal dual-language labels. If a scene needs localized visual text to teach accurately, redesign it or consider language-specific variants later.
3. Match both audio lengths at the scene level: record both early, use natural pauses and adjust wording or edit timings. Do not stretch voices unnaturally or force one-take translation to fit a locked Hindi cut. Preserve approved scene timings, picture lock and soundtrack/SFX stems. Deliver two complete synchronized full mixes (same original/licensed ambience and music, language-specific narration and dialogue), not a bare English voice track that loses the soundtrack. Preserve licensed assets for both languages and cross-platform uses.
4. Preview each language through the player with captions and thumbnails. Test the opening and key verse interpretation with ~5 Hindi-first and ~5 English-first target viewers (include audiences outside current friend circles where practical); do not use a small qualitative sample as a demand estimate.
5. From episode 1–4 track views and watch time by audio language, geography, total retention, relevant comments, return/next-episode behavior, incremental English hours and costs. Use genre and geography filters where Studio supports them. Revenue by audio-language may not be directly available, so use the actual geography/traffic/revenue data and a clearly labelled allocation if necessary; not inferred actual English RPM. If English gets good impressions/retention, keep one channel. If repeated English discovery underperforms after translated titles/thumbnails and several episodes, assess whether audience-specific programming would justify a separate channel.

**Strategy rule:** Do not assume English-speaking viewers are in high-ad-rate markets. Track geographic audience participation, and don't conflate extra tracks with extra views. If language version adaptation changes the substance, consider a distinct video, not simply dubbing one misleading visual sequence.

## Platform architecture

| Platform | Format / funnel | Revenue assumption in pilot |
|---|---|---:|
| **YouTube** | One 6–8 min video per episode, two approved language tracks (when eligible); series playlist; 2–3 original 30–60s Shorts/ep, bilingual when supported; localized metadata/captions | ₹0 |
| Instagram | 30–60s original Reels, test reviewed platform translation or selective localized cuts; carousel source cards; profile link to full series | ₹0 |
| Facebook | Original vertical cuts and occasionally native long edits, only where manageable; test reviewed translations, no watermarks; audience feedback | ₹0 |
| Owned channel later | Opt-in email/website with study notes and source links, consent and privacy; do not build until audiences request resources | ₹0 |

YouTube is the canonical series platform: long-form supports depth, evergreen discovery and more useful watch-time learning. Use Reels/Shorts/Facebook for discovery and test conversion, not multiple unrelated content operations. Same underlying original intellectual work, distinct platform-appropriate edits with coherent stories. Build brand identity, own original assets and source records independent of platform algorithms.

When audience behavior indicates demand, consider a free reading guide, original workbook/course, publisher sponsorship, memberships/scholar Q&A or a licensed educational partnership. Start with trust; not merchandise, apps or a paid course before evidence.

## YPP qualification and content policies | verify in Studio before launch

Official India-expanded YouTube Partner Program, subject to review, channel compliance, eligible country, account/security and terms:

| Gate | Audience threshold | Activity / watch metrics |
|---|---|---|
| Early YPP fan funding & selected features | 500 subs | 3 valid public uploads/90d and 3,000 valid public long-form watch hours/12mo OR 3M valid public Shorts views/90d |
| Full ad and Premium revenue sharing | 1,000 subs | 4,000 valid public long-form watch hours/12mo OR 10M valid public Shorts views/90d |

[Expanded YPP eligibility and geography](https://support.google.com/youtube/answer/13429240). The Shorts feed watch hours do not count toward the long-form watch-hour path; pre-eligibility ads don't mean the creator earns a share. At an illustrative 3.2 minutes eligible average long-form watch time (8 min × 40%), 3,000 hours requires ~56,250 qualifying views; 4,000 hours requires ~75,000. Subscriber gates are separate. Private/unlisted and some other views do not qualify; actual Studio metrics govern.

Watch-page partner share 55% of net ad revenue; Shorts share 45% of allocated Creator Pool; fan-funding share 70% of net revenues. [YouTube partner earnings](https://support.google.com/youtube/answer/72902) · [Shorts revenue](https://support.google.com/youtube/answer/12504220). Video length of 8+ minutes may qualify for mid-roll placements, not guaranteed ads ([YouTube Help](https://support.google.com/youtube/answer/6175006)); do not pad episodes or break immersive dialogue to chase mid-rolls.

**Faceless and AI-assisted does not automatically mean ineligible.** Original, genuinely researched, differentiated teaching, character storytelling and significant creative editing are distinct from mass-produced, minimally varied content, reading other people's text, or low-value image slideshows. Your format has a real risk if it degenerates into interchangeable AI templates with trivial motion. Use rich audio/narration, original writing, intentional visual explanation, distinct episodes and evidence. No fake authority (including claiming avatars are real teachers), misleading claims or duplicated content. [YouTube monetization policies](https://support.google.com/youtube/answer/1311392) · [Spam policy](https://creatoracademy.youtube.com/page/lesson/policy-spam).

Disclose realistic synthetic or materially altered content when required in Studio; disclosure itself does not remove monetization eligibility. Clearly label all reconstructed scenes and synthetic voices where applicable even when not realism-triggered. [Altered/synthetic content policy](https://support.google.com/youtube/answer/14328491). Family-friendly animation is not automatically made for kids; classify intended audience truthfully. Child-directed content has different restrictions including personalized ads. [Audience determination](https://support.google.com/youtube/answer/9528076) · [Made-for-kids features](https://support.google.com/youtube/answer/9527654).

**Meta:** Facebook Content Monetization is invite-only according to [Meta's 2026 announcement](https://about.fb.com/news/2026/03/creator-fast-track-grow-your-audience-earn-money-on-facebook/). Instagram Gifts lists India ([Meta Help](https://srt.facebook.com/help/instagram/523408036294825/)), but access, policy compliance, eligibility and product rollout are account-specific. Instagram Subscriptions, branded content and affiliate routes exist, but the current exact thresholds/account access weren't reliably verified. Meta prioritizes original work and restricts mass-produced and low-value content ([Facebook originality](https://about.fb.com/news/2026/03/rewarding-original-creators-on-facebook/) · [Meta monetization rules](https://srt.facebook.com/help/instagram/512371932629820)). The [Instagram content monetization policy](https://help.instagram.com/2635536099905516) was not directly retrievable; static/slideshow format risk remains unverified in this check. **Assign ₹0 Meta platform payout in all planning cases**, test account eligibility after real posts, and use Meta as discovery and sponsor leads.

Paid partnerships/affiliate links must be transparently disclosed. [YouTube policy](https://support.google.com/youtube/answer/154235) · [ASCI disclosure guidelines](https://www.ascionline.in/wp-content/uploads/guidelines/ASCI_Codes_Guidelines_Book.pdf#page=55). Keep integrity in the category: avoid unverified claims or sponsors that exploit people's beliefs.

---

# 06 · Financial analysis | bilingual model, INR

## What SACHIV found and what we can conclude

I agree that ₹50 was too optimistic to treat as a *base planning assumption for India-first Hindi devotional content*. It was illustrative, not an observed market RPM; I am replacing it with **₹20 Hindi** in the base case. The distinction between Hindi and English is a worthwhile hypothesis, not a fact established by competitor income.

The following public vidIQ display snapshots were independently rechecked on 28 Dec 2026 (unlike SACHIV's slightly earlier numbers, values can move). Dividing display estimates by displayed public views is a rough ratio only because the observation windows and Long/Shorts mix may differ.

| Competitor | Public views displayed (28d) | Displayed modeled ad revenue | Approximate ratio at ₹90/USD |
|---|---:|---:|---:|
| [Bhaktavatsal Productions](https://vidiq.com/youtube-stats/channel/@bhaktavatsal3/) (Hindi devotional, Dec 27) | 1.58M | $390 | ₹22 / 1K |
| [The Divine Tales](https://vidiq.com/youtube-stats/channel/@thedivinetales/about/) (Hindi mythology, Dec 27) | 1.57M | $350 | ₹20 / 1K |
| [Project SHIVOHAM](https://vidiq.com/youtube-stats/channel/@projectshivoham/) (primarily English research, Dec 25) | 902.64K | ~$1,200 | ₹120 / 1K |
| [Pursuit of Wonder](https://vidiq.com/youtube-stats/channel/@pursuitofwonder/) (English illustrated philosophy, Dec 24) | 2.55M | ~$5,600 | ₹198 / 1K |

**Critical limitation:** [vidIQ's own methodology](https://vidiq.com/youtube-stats/top/methodology/) estimates ad earnings by applying assumed RPM to public views, adjusting category, country and format. It does not observe private audience mix, monetized views, actual income or eligibility. Its FAQ sometimes shows a different estimate/window from the headline. Dividing estimated earnings by views largely recovers its *model assumption*, not independent evidence of creator payouts. These channels also differ by geography, genre, catalog age, video length and Shorts share. This makes ₹20 and ₹120 useful downside/upside sensitivity anchors, not proof that English generates 5–10× more on exactly the same content.

Actual YouTube ad prices vary by viewer geography, advertiser demand, season, formats and monetized impressions ([YouTube revenue analytics](https://support.google.com/youtube/answer/9314357?hl=en-IN)). English narration is not a guarantee of US/UK/Australia/Canada traffic; English-speaking Indians may still generate low yields. The international addressable audience is a strong hypothesis worth testing because the incremental production effort is smaller than creating a second video.

### Competition update: cadence and English format

SACHIV's [companion review](./Sachiv-Review-and-Pipeline.md) reports the latest 10 Udbhava uploads had ~73% fewer cumulative views than the preceding 10 and ~3 uploads/week in its Dec 28 snapshot. The exact Udbhava vidIQ page was inaccessible on my recheck, and lifetime counts favor older uploads; do not infer declining equal-age performance or causation. It is a useful caution about volatility, not proof of posting-frequency failure. The independently accessible [Pursuit of Wonder](https://vidiq.com/youtube-stats/channel/@pursuitofwonder/) had ~3.53M subscribers and 2.55M 28-day views as displayed Dec 24; a strong broader English narrated-philosophy format comparator, not proof of subscriber acquisition or sales for our scripture niche. One quality episode every two weeks remains the starting cadence; move toward weekly only when actual joint hours including both language tracks sustain <10–12 hours, accuracy is sound and audiences return. No arbitrary algorithm-driven upload commitment.

## Investment options (two language tracks)

Proposed envelopes, not purchased products/quotes. Existing equipment and subscription costs are incremental only within included quota. Prices use the illustrative ₹90/USD planning FX rate, not a live bank rate. Verify current tax, credit and terms before buying.

| Scenario | One-time setup allowance | Monthly incremental cash | 90-day total | Scope |
|---|---:|---:|---:|---|
| Lean / pilot | ₹1,500–3,000 | ₹500–2,000 | ₹3,000–9,000 | Existing Mac/ChatGPT; Apple trial/₹399 monthly or Resolve Free or open-source editor; narrow local pipeline; books, usage-based dual TTS/own voices, limited review and contingency |
| Standard only after bottleneck proof | ₹2,000–7,000 | ₹3,000–6,000 | ₹11,000–25,000 | One paid image/voice option if necessary; reviewer/asset and translation buffer |
| Premium only after traction | ₹5,000–10,000 | ₹8,000–15,000 | ₹29,000–55,000 | Expanded hero motion, review/voice and art support; advanced editor upgrade only after proof (Resolve Studio ₹31,980 one-time additional, not assumed) |
| Optional storage | ₹6,000–10,000 allowance | – | same | Only if backups/cache need it; not a retailer quote |

**Editor adjustment:** the above envelopes are inclusive budgets, not the sum of every subscription. If all else stays equal and an editor fee is not already included, Apple monthly adds ₹399/month or ₹1,197 over three paid months to the original ₹3,000–9,000 lean range, making ₹4,197–10,197; trim other spend to stay below the ₹10K target where possible. A qualifying trial or free editor preserves the zero-editor-cost baseline. An annual plan is ₹3,999 upfront; Studio purchase is ₹31,980 upfront and outside the pilot cap. Adobe Pro at ₹1,199/month would add ₹3,597 over the first three months but commits to an annual agreement. In the HTML calculator choose an optional extra editor fee for the actual payment month; do not double-count a fee already in cash cost. The original view/RPM scenarios are unchanged.

**Revision 4 motion adjustment:** The lean ranges above are still-first, not a budget for 30% generated motion. At two attempts and ₹90/USD, 290 generated seconds for one 8-minute hybrid episode cost ~₹2,714 via direct Gemini Omni 1080p; two episodes ≈₹5,429 motion alone; with one Apple month ≈₹5,828 before other assets, voices, review or taxes. The first-month ₹5K and 90-day ₹15K caps remain proposed; reduce motion fraction or cadence to fit them. Use actual motion spend in the financial calculator's cash-cost input and count the editor fee only once. See the Section 04 playbook and its model-specific cost table.

**Proposed gates are unchanged:** first-month cap ₹5,000, 90-day cap ₹15,000 (aim <₹10,000). SACHIV's lean ₹1–2.5K/mo and mid ₹4–7K/mo are plausible alternate estimates but not commitments. Use real consumption, not the maximum of each software subscription. Pay no annual commitment; no purchases or publication approved.

English adds translation review, voice direction and recording/render/export/caption QA even when artwork is reused. If 7 minutes × 800–1,000 characters/min × 1.3 retries ≈ 7.3–9.1K characters per language, two 7-minute episodes × 2 languages = ~29–36K characters/month. At Sarvam's ₹2/1K (if an appropriate English voice/plan is verified) ~₹58–72 plus GST for both languages; English may instead use licensed own voices or ElevenLabs, whose Starter quota could be tight depending on model credit multipliers. Judge voice quality, pronunciation, true quotas and commercial licensing, not just nominal price. Initial extra English budget ₹100–500 per episode and 2–4 founder-hours are **planning assumptions** (including review and miscellaneous cost). Time is the bigger incremental expense. No new premium image pipeline for language dubbing alone.

## Revised ad revenue assumptions (post-full YPP only)

The three scenarios below are hypothetical *net creator ad/Premium receipts per 1,000 relevant views*, not observed rates or predicted income. Hindi base ₹20; choose ₹80 English as a cautious exploratory midpoint below the modeled ₹120 English-scripture comparator. Low English ₹25 covers failure to attract sufficiently high-value geographies. ₹120 tested as upside/SACHIV's hypothesis. A ₹200 stretch scenario can be tested in the interactive tool but should not underpin investment.

| Scenario | Hindi long-form yield ₹/1K | English long-form yield ₹/1K | Shorts ₹/1K eligible engaged views |
|---|---:|---:|---:|
| Low | 10 | 25 | 0.50 |
| **Base** | **20** | **80** | **1.00** |
| High | 40 | 120 | 4.00 |

Revenue = H × rH / 1,000 + E × rE / 1,000 + S × rS / 1,000. H/E are mutually exclusive long-form views classified by audio version, not total views counted twice; both include watch-page views from any geography. The inputs are modeled realized yields after platform share; do not multiply by YouTube's share again. YouTube's usual Analytics RPM can include fan funding, so separate ads/Premium to avoid double counting. Model Shorts separately; assume Meta payouts zero. Before eligibility and acceptance all ad/Premium receipts are zero (non-ad revenue can be entered independently, if actually earned).

| Monthly catalog-wide Hindi views | English views | Eligible Shorts views | Low | Base | High |
|---:|---:|---:|---:|---:|---:|
| 40K | 10K | 300K | ₹800 | ₹1,900 | ₹4,000 |
| 200K | 50K | 1M | ₹3,750 | ₹9,000 | ₹18,000 |
| 800K | 250K | 3M | ₹15,750 | ₹39,000 | ₹74,000 |

SACHIV's alternative ₹20 / ₹120 / ₹1 gives ₹2,300, ₹11,000 and ₹49,000 at the same traffic points (not Month-12 forecasts). These traffic levels are **scenarios only**, not targets with an expected date. The founders may never achieve them. The actual YPP review timing and eligibility are unknown; no Month-4, Month-12 or Year-2 income promises.

### Compare identical total traffic (one channel or two)

At 250K total long-form views and 1M Shorts views with base assumptions, Hindi-only produces ₹6,000 (250K × ₹20/1K + ₹1,000). Reallocate 50K of those long views to English at ₹80 and Hindi to 200K: ₹9,000, a ₹3,000 modeled uplift, not new traffic. If 50K English views are truly incremental on top of 250K Hindi views, the modeled extra receipts are ₹4,000. Separate channels do not intrinsically increase this revenue or the price of ads; audience mix and actual monetization do.

### Cash versus economic break-even

Illustrative ₹6,000 monthly cash costs and **40 combined founder-hours × ₹500/hr = ₹20,000** opportunity cost; total ₹26,000. This is an illustration, not your earnings or time commitment. At ₹9K base ad receipts, cash surplus ₹3K versus **economic loss ₹17K**; at SACHIV's ₹120 English yield (₹11K), cash +₹5K and economic −₹15K. Use the tool to vary inputs rather than treating either RPM as truth.

| Traffic blend (base net long yields) | Blended ₹/1K long | Break-even long views, cash ₹6K | Break-even long views, economic ₹26K |
|---|---:|---:|---:|
| Hindi only | 20 | 300K | 1.30M |
| 80% Hindi / 20% English | 32 | 187.5K | 812.5K |
| 50% Hindi / 50% English | 50 | 120K | 520K |
| English only (not our positioning) | 80 | 75K | 325K |

Long-view-only break-even above, before Shorts. If 1M eligible Shorts generate ₹1K, the 80/20 blend needs 156,250 long views to cover cash, and 781,250 to cover economic cost. If 200K Hindi views and 1M Shorts are held constant, 12,500 English views at ₹80 cover the remaining ₹1K cash shortfall, while 262,500 English views cover the ₹21K economic gap. The interactive financial model lets you set each language's views and yields, costs, founder time, incremental non-ad receipts and full YPP qualification, with blend-aware break-even.

**English incremental ROI test:** suppose English production costs ₹100–500 + 2–4 × ₹500/h = ₹1,100–2,500 per episode. With genuinely incremental English receipts at ₹80 per 1K, economic break-even needs ~13,750–31,250 additional English views over the relevant payback window. If it replaces Hindi views, the modeled yield improvement is ₹60 per 1K, needing ~18,334–41,667 view substitutions. This is why translation and dubbing workflow is worth testing, not assuming "free". The video's evergreen revenue may take time to accrue. Consider reach and educational purpose separately from near-term income.

## Non-ad income: sequence by evidence, not subscriber count

My first non-ad experiment would be **a useful, source-verified, original study guide**, initially a free 1–2 page companion to test whether viewers actually want structured learning. Use an optional consent-based feedback/waitlist later; don't collect data or build billing yet. If demand exists, test an affordable paid season workbook/course sample (e.g. a ₹199–499 price *hypothesis*) with a tiny audience, and track willingness to pay, net margins and support workload. An original companion guide strengthens the learning product and brand without making editorial value contingent on follower-dependent sponsorship. A free download is demand evidence, not revenue.

| Route | Illustrative arithmetic only |
|---|---|
| Original paid study guide | 50 copies × ₹120 net contribution after costs = ₹6,000; or 100×₹499 = ₹49,900 gross *before* fees/tax/refunds and content costs; neither is an assumed sale |
| Sponsor (ethical publisher/education) | One ₹10,000 gross agreement if confirmed; no claim that 50K subscribers guarantees rates or deals |
| Membership / scholar Q&A | 100 members × ₹100 illustrative net revenue basis ×70% share = ₹7,000, requires eligible features, participation and repeat value |
| Book affiliates | 50 realized conversions ×₹50 = ₹2,500; disclose partnership and protect source impartiality |
| Institutional licensing and courses | Later, when learning outcomes, permissions and willingness to pay are verified |

Test only one at a time. Keep sponsor integrity and disclosures; never sell access to a fabricated expert, imply health/financial benefits or compromise interpretations for revenue. Ads, education and society impact remain distinct goals. Retain the general market-skew caveat from [CreatorIQ's global 2026 creator survey](https://www.creatoriq.com/press/releases/creatoriq-state-of-creators-report-2026): the reported income distribution is uneven and not a Hindi-specific forecast.

---

# 07 · Validation plan and decision gates

## First 14 days: compare the craft, not the tool

Start with the Section 04 90-second production playbook: six layered stills plus six five-second motion clips, two independent language mixes, and a measured low-motion alternative. Use existing allowances and one approved prepaid generation budget, not multiple new subscriptions.

- Agree on positioning, editorial/production roles, Hindi as the editorial source and a natural English adaptation. Confirm the shared visual timeline and source/rights workflow.
- Read Katha 1.1 from two references, choose one passage, produce a reviewed two-language script and character bible.
- Make one 60–90 second private prototype in Hindi and English using identical assets and trial Apple Creator Studio versus Resolve Free (optional narrow Kdenlive/Blender spot test). Log quality, revision and export effort using the Section 04 decision matrix; choose just one editor.
- Time-box a 4–8h code-assisted assembly of the same scene, using the same approved content and quality criteria. Log human effort and actual cash spend; decline to expand this tooling if the measurable benefit is small or visual quality drops.
- Obtain feedback from about 10 intended adult viewers across both languages; ask what they learned, when attention dropped, whether they would watch the next segment and if it felt credible. Little qualitative testing is not sufficient evidence of demand.

## Days 15–30: first-month gate

Subject to approval, produce and publish episodes 1–2 with both reviewed audio versions where MLA access allows, plus 4–6 original short cuts. Verify channel eligibility first; use the Section 05 fallback if unavailable. Record asset attempts, combined hours, incremental English time/cash, and early qualitative/retention feedback. ₹5K first-month proposed cap. If actual time makes two episodes unrealistic, finish the best one rather than shipping an inferior second video.

## Days 31–60: test repeatability and global reach

After reviewing the first gate, produce episodes 3–4 (not an absolute obligation). Refine the biggest friction in editing/voices/thumbnail/metadata, not everything simultaneously. Compare audio-language views/watch time and geographic distribution. Continue one video/two tracks unless verified access is persistently blocked or evidence supports a distinctly different English product. No 40–60 hour pipeline build until repeated bottlenecks and actual engineering payback are convincing. Test audience demand for a companion study guide before building paid products.

## Days 61–90: decide whether to extend

Aim for six meaningful episodes total and 12–18 original short excerpts, not duplicate Hindi/English uploads counted as twelve long episodes. Assess multilingual audience participation, visual/voice consistency, quality, labor/cost, next-episode interest and actual geo mix. Keep the 90-day proposed ₹15K cap. Assume zero revenue until real YPP approval and actual analytics. Do not forecast monetization date.

### Working success gates (not platform standards)

| Metric | Internal decision signal | Response if weak |
|---|---|---|
| Editorial and rights accuracy | Every episode's claims, verses, source editions, licensed assets and translations reviewed; zero unresolved material issues | Pause and correct; no publication without accuracy |
| Bilingual craft and audio | Both versions intelligible, natural, sync to the same scene timing; independent test viewers understand the teaching | Refine adaptation, timing, captions or voice; do not add more languages |
| Intro retention | ≥50% at 30s (stretch 65%), at least 3 episodes with ≥100 views each | Rewrite hook/audio or simplify first scenes |
| Average percentage viewed | ≥35% long-form, improving toward 40%+ | Improve narrative rhythm and value, not meaningless motion |
| Discovery and language | Track total impressions/CTR and localized discovery; views/watch time by audio language, geography and eligible monetization; compare episodes 1–4 | Localize packaging and validate access; low reach alone is not rejection of content |
| Repeat learning | Rising returning viewers, next-episode interest and substantive comments/questions beyond friend circles | Improve clarity, independent episode themes and sequence |
| Operating efficiency | After learning target 14–22 joint hours bilingual manually or 10–16 pipeline-assisted (measured, not promised); no escalating generation retries | Automate narrow bottleneck only if it saves time; keep biweekly pace |
| Economics | Cash within cap; measure incremental English cost/hours and views per founder-hour; actual after-YPP net revenue if awarded | Adjust cadence, budget and language workflow; don't buy subscriptions on assumptions |

[YouTube retention guide](https://support.google.com/youtube/answer/9314415) · [Intro metric](https://support.google.com/youtube/answer/12942217). Compare videos at similar elapsed ages and consider source-driven traffic differences, especially small samples. Low impressions alone do not establish demand failure.

- **GO:** Trustworthy original learning content + both tracks fit one film + audience signals improve + sustainable production. Continue another season within an approved budget.
- **REVISE:** If English discovery weak despite localized metadata and adequate exposure, test packaging or purpose-built clips; separate channel only when a distinct audience/curriculum is demonstrated or MLA persistently cannot be used. If manual editing bottleneck repeats, develop the appropriate pipeline incrementally.
- **STOP/PAUSE:** If source fidelity/rights, retention or return interest remain weak after meaningful exposure and at least two substantive revisions, or time/cash becomes unsustainable, pause regardless of sunk costs.

---

# 08 · Strategic fit: what this could become

For the long-term institution-building ambition, this is a potentially valuable **owned intellectual property and audience asset**. A brand with trusted, source-verified cultural education could expand into translations, educational materials, curated dialogue experiences, partnerships and eventually a studio with collaborators. That is different from short-term social visibility, and it is not a shortcut to influence.

Build the catalogue and community because you can create genuine value. Keep social impact, business profitability and wealth creation separate scorecards. A useful channel can be worth pursuing even with modest earnings if both founders knowingly value its mission; a profitable channel can still fail editorially if it sacrifices fidelity. Do not confuse the two.

**My recommended next move:** one private 60–90 second bilingual prototype; compare Apple Creator Studio and Resolve Free, then human-crafted and narrowly code-assisted assembly in the winning workflow; validate visuals, pronunciation, meaning and time with existing resources. If approved, publish one canonical video with two audio mixes using native YouTube MLA when available. I would not buy Resolve Studio, full-video AI generation, expensive workstation upgrades or a suite of yearly subscriptions.

The single most important unresolved choice is not the editor. It is whether the channel will be primarily a **philosophical learning experience** or a **devotional storytelling entertainment experience**. Both have audiences, but different expectations, success metrics and positioning. This report recommends philosophical learning presented as cinematic storytelling, without compromising the metaphysical context.

**Research scope:** includes SACHIV’s attributed independent review, rechecked vidIQ model methodology/snapshots (not earnings), YouTube MLA and channel architecture, verified vendor-neutral editor costs/capabilities, open-source alternatives and current automation-tool constraints, representative competitor samples across public YouTube, Instagram, Facebook and owned sites, and transparent revised planning assumptions. Investigation does not establish full market size, competitor earnings, your actual RPM, reviewer rates, a guaranteed subscriber count, or the final appearance of the reference video. No channels created, purchases made, outreach, or recurring tasks; these two reports are revised for the already approved shared repository. The proposed schedule, budgets and release gates are recommendations for your review.

---

# 09 · Legal boundaries (added by SACHIV, 28 Dec 2026)

**The original Sanskrit text is free for anyone to use; almost everything built on it in the last 60 to 80 years is not.** Keep your own translation, script, voices and pictures, and most legal risk disappears. This section is general information from public sources, not legal advice; the death dates and terms below should be checked by a lawyer before you rely on a particular edition.

## Texts, translations and commentaries

In India, a literary work stays protected for 60 years from the start of the year after the author dies ([Copyright Act, section 22](https://copyright.gov.in/Copyright_Act_1957/chapter_v.html)). A translation or commentary is a new work with its own copyright, even when the Sanskrit underneath is ancient. YouTube’s Content ID and global viewers also bring in US law, where works published before 1931 are now public domain.

| Translator or commentator | Died | Free in India from (estimate) | What you can do |
| --- | --- | --- | --- |
| Original Sanskrit, Shankara’s bhashya in Sanskrit | Ancient | Free | Quote, recite and translate freely |
| Max Müller (Sacred Books of the East) | 1900 | Free | Quote freely in India and the US |
| Swami Paramananda (1919 English translation) | 1940 | Free | Quote freely in India and the US |
| Jayadayal Goyandka (Gita Press) | 1965 | Jan 2026 | Likely free, but check that the edition is his own, unrevised text |
| Hanuman Prasad Poddar (Gita Press) | 1971 | 2032 | Read and learn from it; don’t reproduce |
| Swami Nikhilananda (Ramakrishna Mission) | 1973 | 2034 | Read; don’t reproduce |
| S. Radhakrishnan | 1975 | 2036 | Read; don’t reproduce |
| A. C. Bhaktivedanta Swami Prabhupada (ISKCON) | 1977 | 2038; the trust enforces actively | Read; don’t reproduce |
| Swami Gambhirananda (Ramakrishna Mission) | 1988 | 2049 | Read; don’t reproduce |
| Eknath Easwaran | 1999 | 2060 | Read; don’t reproduce |
| Swami Ramsukhdas (Gita Press) | 2005 | 2066 | Read; don’t reproduce |

**Do:** translate the Sanskrit yourselves, using modern translations only to understand it; credit the editions you consulted; quote a modern translation only in a short line with credit, when you are commenting on it. **Don’t:** read a modern translation or commentary aloud, show its pages, or paraphrase it closely line by line. India’s fair-dealing exception ([section 52](https://copyright.gov.in/Copyright_Act_1957/chapter_xi.html)) is narrow and is not a licence for monetized narration.

## Audio

- **Recitations and bhajans:** the Sanskrit is free, but every recording is protected as a sound recording, and the singer has performer’s rights. Record shlokas yourselves or pay someone under a written agreement that assigns the rights to you.
- **Music:** a raga is free; a specific composition or recording is not. Use YouTube’s Audio Library (YouTube only), properly licensed stock music, or your own. Never use film songs or popular bhajan tracks.
- **AI voices:** use only the stock or licensed voices a TTS plan gives you, on a plan that allows commercial use. Indian courts have protected voices as part of personality rights; Bombay High Court held in Arijit Singh’s case (2024) that cloning his voice without permission could itself be a violation ([LiveLaw, Aug 2026](https://www.livelaw.in/articles/regulation-injunction-indian-courts-shaping-india-ai-policy-544519)). Never clone or imitate a known actor, singer or preacher. Cloning your own voices is fine.

## Images and AI art

- **Ownership:** OpenAI’s and Midjourney’s paid terms give you rights in what you generate, but Indian copyright law expects a human author, so purely AI images may not be protectable. Others could copy them. Your scripts, voices and the edited film are clearly yours.
- **Style and characters:** don’t prompt for a living artist’s style, a studio’s look, or existing characters from TV serials or films.
- **Deities:** no law bans depicting them, and traditional iconography is safe ground. The risk is a portrayal people read as mocking or obscene; keep depictions respectful and follow established iconography.

## Platform rules

- **YouTube AI disclosure:** required only for realistic content, such as a real person saying something they didn’t or a realistic fake event ([YouTube Help](https://support.google.com/youtube/answer/14328491)). Clearly illustrated, mythological art generally doesn’t need it; disclosing anyway does not hurt monetization, so tick it when unsure.
- **Inauthentic content:** the July 2026 rule on template-made content and slideshows, covered earlier, is the main monetization risk.
- **Audience setting:** a family-friendly series is not automatically “made for kids.” Mark it as not made for kids unless children are the main audience, which also keeps comments and personalised ads on.
- **Meta:** label AI content when Instagram asks; avoid reposting anything with another creator’s watermark.

## Indian law on content

- **Religious feelings:** the Bharatiya Nyaya Sanhita, 2023 punishes deliberate and malicious acts meant to outrage religious feelings (section 299, formerly IPC 295A), promoting enmity between groups (section 196, formerly 153A), and words said with deliberate intent to wound religious feelings (section 302, formerly 298). Genuine, respectful scholarship is not the target, but complaints can still be filed. Present differing schools fairly, avoid comparing religions, and keep politics out.
- **AI labelling under the IT Rules:** the [2026 amendment](https://www.nishithdesai.com/research-and-articles/hotline/technology-law-analysis/deepfakes-disclosure-and-due-diligence-unpacking-indias-sgi-amendments-15532) (in force Feb 20, 2026) requires labels on AI content that looks real and could pass for a real person or event. The duties fall mainly on platforms; you must answer their AI declaration truthfully. Stylised illustration of mythology probably falls outside, but it is a grey area, so declare when unsure. Platforms must now remove flagged content within 3 hours, so expect fast takedowns if someone complains.

## Name and business setup

- **Trademark:** search the name on IP India first, then file in class 41 (education and entertainment), and later class 9 (digital media) and class 16 (books). E-filing costs ₹4,500 per class for an individual or small business ([IP India](https://www.ipindia.gov.in/pages/trade-marks/learn/forms-and-official-fees)). A generic word like “Upanishad” alone can’t be registered; pair it with a distinctive brand name.
- **Structure:** start as a sole proprietorship in one founder’s name, which needs no registration. Move to an LLP once there is steady income, a sponsor who wants an entity, or a need to split ownership formally. Either way, put a short written agreement between the two of you on who owns the channel and the content.
- **GST:** YouTube’s payments come from Google abroad and count as zero-rated exports. Registration is needed once total service turnover crosses ₹20 lakh a year; Indian sponsors then attract 18% GST ([Cleartax](https://cleartax.in/s/gst-on-youtube-income)).
- **Income tax:** the income is business income in the owner’s name. Submit tax details in AdSense so Google applies the India-US treaty rate on US-viewer earnings; ask a CA which presumptive scheme fits.
- **Employer policy:** a founder who is employed should check their employer's code of conduct and employment agreement on outside business activities, disclose the venture if required, and keep company time, devices and information out of it. Each founder has to check this personally.

## When a lawyer or CA is worth it

| Need | Who | When |
| --- | --- | --- |
| Founders’ agreement, LLP setup | Business lawyer | Before real money comes in |
| Clearance of any modern edition you want to quote at length | Copyright lawyer | Before using it |
| Trademark search and filing | Trademark agent | When the name is final |
| GST, income tax, AdSense tax forms | Chartered accountant | When the channel joins YouTube’s Partner Program |
| Employer policy questions | Your HR or legal team | Before launch |
| A legal notice or police complaint | Lawyer, the same day | If it ever happens |
