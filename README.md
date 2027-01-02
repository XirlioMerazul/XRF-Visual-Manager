
<img width="1709" height="960" alt="XRF Visual Manager" src="https://github.com/user-attachments/assets/545347fa-387b-4c8e-8a3e-1345c3a22641" />


WHAT IS THIS?

XRF (Xirlio's Realistic Fantasy) Visual Manager is an almost obsessively tweaked Multi-LUT graphical setup, that's meant to replace multi-shader technique setups and alleviate some of the performance issues that come with them.
The setup comes with 4/5 of my custom made LUTs (1 LUT has remained open for the future) as well as the WORK IN PROGRESS custom XRF Visual Manager shader .fx file. This is a project which I've started roughly 2 years ago and have decided that it's time to finally allow public testing. 
This is an AI assisted project.  After figuring out stuff myself for the initial year and a half of this project, the AI has helped me implement techniques, troubleshoot and fix issues which would've taken far longer to address with my limited time and resources. While people may not like AI in general, it helps speed up progress as a tool.

What you require to get this running: 

Reshade + the game of your choice.
While ReShade 6.8.0 is the recommended version, any ReShade version past this should work fine. This includes ReShade versions with add-on support and add-ons like RenoDX or DLSS5NR related add-ons.

NOTE: Best usage scenario is when you pair it up with something like RenoDX, however know that it's not mandatory, but it does give the best results.

Install ReShade, select the game's API and drop the files in the same directory where ReShade was installed for your game. 

Note that  DX10/11/12 and Vulkan were the only ones tested, it has not be tested on VR games as I do not own any VR hardware.


Here are my reasons for creating this in the first place:

I've been working with ReShade shaders and the creation of graphical presets and LUTs for the past 6-7 years (no pun intended). 
Reshade shaders tank FPS, the more shader techniques you add, the more FPS you lose. While this shader does tank FPS, from my experience it tanks way less than the normal use of ReShade, which relies on multiple shaders. Not only that, but I have had a need for a  proper Multi-LUT setup for the longest time. Then there's the issue of technique/shader load order, which you no longer need to worry about, as this setup pretty much allows you to control everything without the need of priority loading any of the techniques.

You can also bake your LUT directly with this shader, without the need of downloading any extras, this feature may be expanded upon in the future.

NOTE: This is a work in progress and there are still some issues, most notably, the menu detection not working correctly or in some cases at all. Also note that most settings will require per-game tweaking of the parameters, depending on the game and on your screen's blacks, whites, contrast, etc.

I have provided what I consider to currently be the best universal settings in general, for both visuals and performance, please consider tweaking the parameters according to your monitor settings and/or tastes in visuals.


The shader has been tested on the following games, without issues:
- STALKER 2
- STALKER ANOMALY/GAMMA
- Cyberpunk 2077
- No Man's Sky
- Black Myth Wukong
- Phantom Blade Zero
- Crimson Desert
- Stellar Blade
- Baldur's Gate 3
- Skyrim
- Fallout 4
- Palworld
- Metro Exodus
- Elden Ring
- Dragon's Dogma 2
- The Sims 4
- Total War Warhammer 3
- Forza Horizon 4
- Monster Hunter Wilds
- Red Dead Redemption 2
- Grand Theft Auto 5 (Legacy)
- Days Gone
- Mount & Blade II: Bannerlord
- Yakuza 0
- Hogwarts Legacy

  
Features contained in this multi-technique shader (probably more to come):
- Master Strength – global blend with original frame
- Display nits – With SDR/HDR and gamma selection
- Depth setup – reversed / log / upside-down, far plane, FOV + depth/normal preview
- Depth repair  – attempts to automatically fix broken depth, based on user configuration
- Sky Save – depth-based sky protection (whole shader or lighting only) + mask debug
- Menu Detection – fades SSGI/Ambient on menus/loading screens (with freeze frame detection)
- White Balance (Temp / Tint)
- Scene Brightness – adjustable EV for bright/dark scenes (stacks with and on top of auto exposure)
- Adaptive Tonemap (Reinhard/Filmic + Auto Exposure)
- Pseudo-HDR local contrast
- Levels / Gamma / Exposure / Contrast / Highlights / Shadows / Whites / Blacks8-band Selective Color (Hue/Sat/Lum + range)
- Presence: Texture, Clarity (shadow/highlight split), Vibrance, Saturation (with protect)
- Technicolor dye look
- Multi-LUT (5 slots, independent strength/chroma/luma)
- Auto Color Correction (post-LUT global + local cast, Auto Levels)
- Color Calibration palettes (8 bands, mix or override)
- Ambient Light – dual-radius remove/add + colored sky/fill (auto-sample sky color)
- XRF SSGI – hemisphere GI rays, bounce, AO, emitters + sky light, denoise + temporal, reduced-res
- Bloom – mip-chain, threshold + hotspot detection (real lights only)
- Reflections – material-aware SSR (flatness/texture/wetness filters), thickness-tested rays, reduced-res
- DoF – multi-sample bokeh (circular/hex/oct), auto-focus, highlight boost, CoC debug
- Vignette – radius/stretch/curve, 4 blend modes, colorable
- Sharpen – unsharp + halo clamp, noise/depth masks
- LUT Bake overlay (export procedural grade)
- Clipping mask, luma curve, optional histogram
- Per-feature buffers: depth/normal, sky mask, CoC, SSGI, bloom, reflections, menu state, etc.

NOTE: SSGI medium recommended for performance reasons, do not go higher. The depth-buffer needs to be set up per game.


My desktop setup on which this shader was created:
RTX4070 12GB GPU
13th Gen Intel i7-13700F CPU
32GB DDR5 4400Mhz RAM
