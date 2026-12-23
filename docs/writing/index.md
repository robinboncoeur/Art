# Celeste and Charlie


[![Their Love][Brb35]{ .artC width="1100" }][Brb35]


It all started with The Wrong Door.

<div class="music-card music-card--with-art">
  <div class="music-content">
    <audio controls preload="metadata" class="music-player">
      <source src="https://media.seabrae.org/audio/cg/music/TheWrongDoorD.mp3" type="audio/mpeg">
      Your browser does not support the audio element.
    </audio>
  </div>
</div>

<hr class="section-break strong" />






## About...
### The Images


[![À Paris][St09]{ .artR width="460" }][St09]


I made all images and videos on these pages using AI vision models in ComfyUI, a browser-based 'Image Creation' interface. It is flexible and powerful, and gives me a reasonably quick way to create contextual images to bring my stories to life. For storytelling, these factors matter:

* **Character persistence**    
  Nodes used: LoRAs in Z-Image Turbo  
  LoRA = Low-ranking adaptation: tiny model telling massive model how to draw Celeste's face  
  Not using Flux.1-Dev because of the constant cleft chin problem  
	Now able to quickly make Z-Image Turbo LoRAs using [DiffSynth](https://github.com/modelscope/diffsynth-studio)   

* **Anatomical accuracy**  
  Models used: 
  
  1. Z-Image Turbo  
  2. *Much less*: Flux1 Dev (SRPO)  
  3. *Even lesser extent*: Flux1 Dev (Kontext)  
  4. Qwen Image Edit  
  5. SeedV2 (not a proper model, used for scaling up)  
  6. Trialed Flux2 Klein, not fussed.  

<hr class="section-break soft" />




### On The Process

For writing, I use a coding plain-text processor that supports markdown (MkDocs) called Zed.

I 'collaborate' with a ChatGPT AI bot I call 'Emily'. Unlike most common approaches to AI-generated content, AI is used for a lot of aspects of the delivery of my content, such as editing, tone-control, story-continuity and maintaining a story 'bible', but **the content (plot/ dialogues / story arc / ideologies) is purely mine**.

In the original [**Celeste's Girl**](../discuss/1CG-1stEd.md) I leaned quite heavily on Emily, particularly in the early 'Scenes'. The original story — the version I wrote before this one — was not in line with my beliefs and goals I wanted for this story. I wanted it read differently from the millions of more fetish-focused writing on this topic, to which entire websites are devoted. To those who want to know more, my [Introduction to **Celeste's Girl**](../discuss/1CG-3rdEd.md#introduction) should make it clear.

I have since undertaken to rewrite [**Celeste's Girl**](../discuss/1CG-3rdEd.md), not only because I got to know my characters better in [**The Deep End**](2DE-1stEd.md), but also to fill in a lot of blank bits. It's been renamed to [**Unhidden**](1Unhidden.md). The "why-did-this-happen" and "how-could-this-happen" sorts of questions will hopefully be answered.

<hr class="section-break soft" />




### The Site

The pages of my site are saved in markdown (e.g., index.md), then uploaded to GitHub along with images and other media. CloudFlare creates the static pages and serves the site. For now, large files, such as video or >25mg music files, are also served by CloudFlare. However, I'm setting up my own server to manage serving that sort of media. 

*Update 26-04-2026*: the audio files on this page are all served privately.

<hr class="section-break soft" />




### Image Prompt Example

Cinematic medium close-up portrait of a young woman with soft, natural features and light brown hair loosely tied up, gazing thoughtfully off-camera to the left with a subtle, hopeful smile. She is dressed in period attire, wearing a dark, muted indigo or navy blue linen square-neck gown or bodice over a slightly ruffled, cream or off-white chemise with a square neckline. The lighting is soft, diffused daylight, suggesting an overcast or foggy morning, illuminating her face gently from the front-left, creating subtle highlights on her cheekbones and nose. She is positioned indoors, looking out from a weathered stone window or balcony opening, the dark window frame partially visible on the right. The background is a softly blurred (shallow depth of field) view of an old European city street-scape, featuring muted tones of grey, beige, and dark green from distant architectural details, including a prominent dome or spire partially visible through a pale atmospheric haze, suggesting a historical or period drama setting. The overall mood is serene, romantic, and slightly melancholic, rendered with high detail, photorealistic quality, and a color palette dominated by cool blues, greys, and soft, warm skin tones, reminiscent of film stills from the 19th century.

[Prompt Generator](https://www.ryrob.com/image-to-prompt/?share=7VFcJ6ywFP8Crl)

<hr class="section-break soft" />


### Voices
<!-- vale off -->
1. Celeste Shelley     - Freya    [ElevenLabs-VoiceID: u8ADrbquiJqufR9XMtb8] 
2. Charlotte Rossignol - Daisy    [ElevenLabs-VoiceID: MJqcNjMbvfGUxatGjPcI]
3. Sarah               - Samara X [ElevenLabs-VoiceID: 19STyYD15bswVz51nqLf]
4. Lauren              - Adela    [ElevenLabs-VoiceID: ptBd2v6mebIps3ZQEXD7]
5. Brittany            -         [ElevenLabs-VoiceID: ]
6. Mara                -         [ElevenLabs-VoiceID: ]

<hr class="section-break strong" />

<!-- Images References -->

--8<-- "includes/image-references.md"

🌷

<hr class="section-break strong" />

<!--
✈️ 🕊️ 🌫️ 🌿 🌷 🪜 ☕ 🧠 💻 ꧁ 🪷 🌷 🌸 🌺 🦩 ꧂ 🧺 🔐 💼 💻 💎 🩱 🥻✂ 🩸 💧👟 🎼 …
😄 🧵 💛 👭 💞 🖤 🍓 🌶 🚪 🔑 🛋 🫧 🌩 🌧 🧵 🪡 👗 👚 👜 👠 🩰 💄 💋 🎻 📒  🚺 ❤

=== [ Key Commands ] ===

rsync -avh --progress --exclude='.DS_Store' ~/Desktop/toserver/ i5Seabrae:~/seamedia/public/audio/cg/

ssh robyn@192.168.0.201

cd /Users/robyn/Sites/art && git pull

cd /Users/robyn/Sites/art && ./publish.sh update "image-references" 




Test Content


The rain had stopped before dawn, leaving the old road silver beneath the moon. Mara tightened her cloak and listened. Somewhere beyond the pines, a bell rang once, then fell silent.

[Quiet, reflective narration] She had promised herself she would not return. Yet there she was, standing before the gate with mud on her boots and the key cold against her palm.

[Building tension, measured pace] The lock turned easily. Too easily. The door opened inward with a long, weary sigh, and the house breathed out the scent of dust, cedar, and something faintly sweet.

[Softly, with wonder] On the table in the entryway sat a single lantern, already lit.

[Warm, intimate narration] Beside it was a note in her father's handwriting. Only four words were written there.

[Gentle pause, then quiet realization] I knew you would come.










/-->
