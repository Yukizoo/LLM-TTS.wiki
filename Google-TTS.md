# google tts service 
- https://cloud.google.com/text-to-speech?hl=en#all-features
# AudioLM:A Language Modeling Approach to Audio Generation
 
- https://google-research.github.io/seanet/audiolm/examples/
- implementation of AudioLM : https://github.com/lucidrains/audiolm-pytorch

- [AudioLM: a Language Modeling Approach to Audio Generation (research.google)](https://research.google/blog/audiolm-a-language-modeling-approach-to-audio-generation/)


# SPEAR TTS
- Abstract. We introduce SPEAR-TTS, a multi-speaker text-to-speech (TTS) system that can be trained with minimal supervision. By combining two types of discrete speech representations, we cast TTS as a composition of two sequence-to-sequence tasks: from text to high-level semantic tokens (akin to "reading") and from semantic tokens to low-level acoustic tokens ("speaking"). Decoupling these two tasks enables training of the "speaking" module using abundant audio-only data, and unlocks the highly efficient combination of pretraining and backtranslation to reduce the need for parallel data when training the "reading" component. To control the speaker identity, we adopt example prompting, which allows SPEAR-TTS to generalize to unseen speakers using only a short sample of 3 seconds, without any explicit speaker representation or speaker-id labels. Our experiments demonstrate that SPEAR-TTS achieves a character error rate that is competitive with state-of-the-art methods using only 15 minutes of parallel data, while matching ground-truth speech in terms of naturalness and acoustic quality, as measured in subjective tests.
- https://google-research.github.io/seanet/speartts/examples/
- ![spear_arch](https://google-research.github.io/seanet/speartts/examples/spear_arch.png)

- Broader impact
At the same time, we acknowledge that **the ability to mimic a voice can have numerous malicious applications, including bypassing biometric identification for the purpose of impersonation. Thus it is crucial to put safeguards against the misuse of SPEAR-TTS** and, as an initial step, we verify that speech produced by SPEAR-TTS can be reliably detected by a classifier (see Appendix E). In the future, one can explore other approaches for detecting synthesized speech, for example by audio watermarking.