This page lists possible projects that could be (im)ported to DISTRHO-Ports.

Some notes, do not list plugins:
1. which already exist in some other version (e.g. MVerb)
2. that will not be very useful (e.g. yet another basic filter)
3. that do not use [https://github.com/DISTRHO/juce/tree/juce6 JUCE]
4. have external dependencies that are not open-source

Try to provide a description or note about the plugin, not just list raw URLs.
Thank you  -- falkTX


# Real nice to have

### Beats & drums
* https://github.com/tomto66/Topiary-Beatz

### Percussion
"the sound of water in a swinging metal water bottle being tapped is amazing"
* https://github.com/jatinchowdhury18/modal-waterbottles

Modelled prepared piano.
* https://github.com/Princeton-CDH/bitKlavier

### Sampler
* https://github.com/ffont/FreesoundSimpleSampler - A simple JUCE sampler plugin which demonstrates the use of the freesound-juce API client. The user can create a textual query to Freesound.org and 16 random sounds are loaded in a sampler.

### Various
* https://github.com/sophiapoirier/destroyfx - http://destroyfx.org/ - dfx plugins

# Seem good enough? To verify

### Graphic EQ (similar to x42-eq and eq10q, so perhaps not the most useful)
* https://github.com/ffAudio/Frequalizer

### Visualizer, can go fullscreen, renders at 60fps
* https://github.com/once-returner/signalizer  
* http://www.jthorborg.com/index.html?ipage=signalizer

### Sonobus
* https://github.com/essej/sonobus - real-time network audio streaming collaboration tool

# Possible "more of the same" but perhaps useful projects

### envelope-filter/autowah
* https://github.com/kcuric/sweeper

### Distortion
* https://github.com/elk-community/temper - builds upon traditional waveshaping techniques using modulated filter coefficients to produce a unique phase distortion

### Source separation
* https://github.com/james34602/SpleeterRT [*](https://github.com/deezer/spleeter/issues/276)

### Arp
* https://github.com/LibreArp/LibreArp [[*](https://gitlab.com/LibreArp/LibreArp/-/issues/18)]

### Delay
* https://github.com/Chowdhury-DSP/ChowMatrix - Matrix delay effect

# Software that probably won't have an LV2 target until JUCE officially supports it
Dump [from milkii](https://github.com/mxmilkb/carla-modular-synth-tests/wiki/WaitingForJUCE)

* https://git.iem.at/audioplugins/IEMPluginSuite
* https://github.com/FigBug/VirtualAnalog
* https://github.com/danielrothmann/Roth-AIR - multiband processing
* https://github.com/fedden/juceSynths
* https://github.com/theaudioprogrammer/juceSynthFramework
* https://github.com/juandagilc/Audio-Effects
* https://github.com/christophhart/HISE/issues/75 - sample based instruments
* https://github.com/getdunne/VanillaJuce
* https://github.com/buosseph/JuceEqualizer
* https://github.com/p-i-/Piano
* https://github.com/jatinchowdhury18/MasterEars
* https://github.com/jatinchowdhury18/NewMixer
* https://github.com/jatinchowdhury18/Bad-Circuit-Modelling
* https://github.com/jatinchowdhury18/CHOW
* https://github.com/jatinchowdhury18/ShiftyLoop
* https://github.com/jatinchowdhury18/KlonCentaur
* https://github.com/webprofusion/OpenAudio
* https://github.com/sbadon122/ATLAS-06-Synthesizer
* https://github.com/chikashimiyama/WaveSetWizard
* https://github.com/AustrianAudio/AmbiCreator
* https://github.com/AustrianAudio/PolarDesigner
* https://github.com/ffont/FreesoundSimpleSampler

# LV2 features not yet in JUCE 

* https://github.com/juce-framework/JUCE/issues/664 - Support for JACK/LV2 CV port metadata