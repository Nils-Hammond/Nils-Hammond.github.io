# Temporary Unity build test

1. In Unity, under Player Settings > Publishing Settings, set Compression Format to Disabled
   (or enable Decompression Fallback), then build.
2. Copy the build's contents (index.html, Build/, TemplateData/, and StreamingAssets/ if present)
   into `game/`, replacing the placeholder index.html.
3. Commit, push, and open https://nils-hammond.github.io/unity-test/

To remove: delete the whole `unity-test/` folder. Nothing else on the site refers to it.
