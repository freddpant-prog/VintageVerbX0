YOUR OWN PLUGIN - VintageVerb X - Like Dragonfly, but YOURS
============================================================
This is YOUR plugin source. It builds to VintageVerbX.vst3 with YOUR name and YOUR interface inside.

EASY WAY - Build in cloud (no Visual Studio on your PC):
1. Go to github.com > New repository > Name it VintageVerbX > Upload this whole folder
2. Click Actions tab > Click "Build VintageVerb X VST3" > Run workflow > Wait 5-8 minutes
3. Click the finished run > Download "VintageVerbX.vst3" artifact
4. Copy VintageVerbX.vst3 folder to C:\Program Files\Common Files\VST3\
5. FL Studio > Options > Manage Plugins > Find Plugins > You will see VintageVerb X (not Dragonfly)

YOUR INTERFACE:
- Dark charcoal + orange, title VINTAGE VERB X, subtitle Freddie Audio
- Knobs: Mix, Decay, Pre-Delay, Size, Damping, Width, Low Cut, High Cut, Shimmer, Ducking, Saturation, Freeze
- To change: Edit Source/PluginEditor.cpp - change colours, text, knobs. Edit PluginProcessor.cpp to change sound.

FASTEST WAY TODAY (no GitHub, 2 minutes):
- Install Cabbage free from cabbageaudio.com
- Open VintageVerbX.csd (your other file) in Cabbage
- File > Export > Export as VST3 > Name it VintageVerbX > Save to C:\Program Files\Common Files\VST3\
- FL Studio will detect it as VintageVerb X with YOUR interface.
