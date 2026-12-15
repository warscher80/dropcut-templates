# Speech model for TaktReel auto captions

`ggml-base-q5_1.bin` – OpenAI Whisper "base" (multilingual), converted and quantised for whisper.cpp
(source: https://huggingface.co/ggerganov/whisper.cpp). Used on-device only; audio never leaves the phone.

- Whisper model weights: MIT License, Copyright (c) 2022 OpenAI – https://github.com/openai/whisper/blob/main/LICENSE
- whisper.cpp / ggml: MIT License, Copyright (c) 2023-2026 The ggml authors – https://github.com/ggml-org/whisper.cpp/blob/master/LICENSE
- SHA-256: 422f1ae452ade6f30a004d7e5c6a43195e4433bc370bf23fac9cc591f01a8898

`ggml-small-q5_1.bin.part0` … `part3` – optional, more accurate Whisper "small" (multilingual, q5_1), same source and licences.
Split into 4 parts because GitHub limits files to 100 MB; concatenate in order (`cat part0 part1 part2 part3`).
- SHA-256 of the joined file: ae85e4a935d7a567bd102fe55afc16bb595bdb618e11b2fc7591bc08120411bb (190 085 487 bytes)
