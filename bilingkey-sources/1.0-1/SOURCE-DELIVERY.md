# BilingKey 1.0 language resources — corresponding source

Published for BilingKey 1.0 (1), 2026-12-08.
https://lucky202408.github.io/bilingkey-sources.html

This archive contains the source snapshots, attribution, modification scripts,
text model, compiled language resources, and dependency sources used by the
language-data build. SOURCE-MANIFEST.json records the exact supplied bytes.
The software application's Swift/UI source and signing information are not
part of this language-data archive. No user learning data is included.

See ThirdParty/SOURCES.md and BilingualKeys/Legal/Licenses for the component
licenses. Essay-derived resources retain LGPL-3.0; Tatoeba attribution remains
applicable to the derived model. This archive does not change existing licenses.
The original BilingKey modifications to those data and the supplied data-build
scripts are provided under GNU LGPL v3. Third-party code retains its own license.
The supplied RimeBridge build adapter may be used, modified and redistributed
under GNU LGPL v3 for rebuilding these resources. This grant does not change
the license of application code outside this archive.

The application's standard EULA does not restrict rights granted by the
included open-source licenses. In particular, it does not restrict modification
of covered resources or reverse engineering for debugging such modifications.
Upstream copyright notices, GNU LGPL v3 and GNU GPL v3 are included in
BilingualKeys/Legal/Licenses and the original source directories.

Modification steps performed by tools/build_language_assets.py:

- Normalize the pinned Essay and Tatoeba snapshots to Simplified Chinese.
- Generate additional Pinyin entries with the pinned pypinyin version.
- Combine public sentence counts and transformed vocabulary frequencies.
- Generate bounded next-word suggestions and apply prediction_entities.json.
- Compile schemas/dictionaries and the Octagram model using the supplied tools.

To regenerate in a copy of this directory on Apple Silicon macOS with Xcode
command line tools, Python 3, CMake, and Boost 1.83+ installed:

```sh
python3 -m venv .venv
.venv/bin/pip install -r tools/language-assets-requirements.txt
.venv/bin/python tools/build_language_assets.py
bash tools/build-librime-ios.sh macosx
bash tools/build-rime-data.sh --rebuild-language-models
```

The archive includes the editable TSV model so the model can also be rebuilt
without repeating the Python transformation. The original dictionary snapshots
and generated YAML/TSV files are supplied as editable text, alongside compiled
outputs. Build tools may create platform-dependent binary differences.

These separately packaged language data are not statically linked LGPL code.
The input engine is BSD-licensed; its dependency sources are also supplied to
make the data compilation reproducible. This delivery supplies the editable
form and transformation/build material for the data actually distributed.
Keep this versioned archive available for as long as its corresponding app
version is distributed, and do not replace it when releasing later versions.
