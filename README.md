# Sign Language AI — Research & Engineering Map

[![GitHub stars](https://img.shields.io/github/stars/yayayru/AI-for-Sign-language?style=social)](https://github.com/yayayru/AI-for-Sign-language/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/yayayru/AI-for-Sign-language?style=social)](https://github.com/yayayru/AI-for-Sign-language/network/members)
[![License](https://img.shields.io/github/license/yayayru/AI-for-Sign-language)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/yayayru/AI-for-Sign-language)](https://github.com/yayayru/AI-for-Sign-language/commits/master)

> A curated research and engineering map of **AI for sign languages**: papers, datasets, benchmarks, models, open-source tools, annotation workflows, and deployment practices.

**Last reviewed:** 1 December 2026 · **Scope:** research and practical development · **Contributions:** welcome

Sign languages are natural languages with their own grammars, lexicons, regional varieties, and communities. They are not universal, and they are not simply spoken languages expressed with the hands. Building useful AI therefore requires more than hand-gesture classification: systems must model movement over time, both hands, body posture, facial expression, mouthings, spatial grammar, fingerspelling, and context.

This repository is intended as a practical starting point for researchers, ML engineers, students, interpreters, accessibility teams, and Deaf-led technology projects.

<p align="center">
<img src="resources/img/banner.png" atl="banner"/>
</p>

---

## Contents

- [Start here](#start-here)
- [What is Sign Language AI?](#what-is-sign-language-ai)
- [Task taxonomy](#task-taxonomy)
- [Research landscape](#research-landscape)
- [Selected papers and surveys](#selected-papers-and-surveys)
- [Datasets and corpora](#datasets-and-corpora)
- [Open-source tools and engineering resources](#open-source-tools-and-engineering-resources)
- [Evaluation and benchmarking](#evaluation-and-benchmarking)
- [Practical project blueprint](#practical-project-blueprint)
- [Open research problems](#open-research-problems)
- [Ethics, accessibility, and deployment](#ethics-accessibility-and-deployment)
- [How to contribute](#how-to-contribute)
- [Citation and license](#citation-and-license)

## Start here

| If you want to… | Start with… |
|---|---|
| Understand the field | [2025 deep-learning survey](https://doi.org/10.1016/j.patcog.2025.111475), [2026 machine-learning survey](https://doi.org/10.1016/j.cosrev.2026.100895) |
| Train an isolated sign recognizer | [MS-ASL](https://www.microsoft.com/en-us/research/project/ms-asl/), [WLASL](https://dxli94.github.io/WLASL/), [AUTSL](https://cvml.ankara.edu.tr/datasets/) |
| Study continuous recognition or translation | [PHOENIX14T](https://www-i6.informatik.rwth-aachen.de/~koller/RWTH-PHOENIX-2014-T/), [CSL-Daily](https://ustc-slr.github.io/datasets/2021_csl_daily/), [How2Sign](https://how2sign.github.io/), [OpenASL](https://github.com/chevalierNoir/OpenASL) |
| Explore large-scale, in-the-wild data | [YouTube-ASL](https://github.com/google-research/google-research/tree/master/youtube_asl), [BOBSL](https://www.robots.ox.ac.uk/~vgg/data/bobsl/), [BSL-1K](https://www.robots.ox.ac.uk/~vgg/research/bsl1k/) |
| Work on multilingual or low-resource sign languages | [SignCLIP](https://aclanthology.org/2024.emnlp-main.518/), [iSign](https://exploration-lab.github.io/iSign/), [LSA-T](https://midusi.github.io/lsa-t/), [MoSL dataset paper](https://doi.org/10.1016/j.dib.2025.112395) |
| Build sign-to-text models with fewer gloss annotations | [SignLLM](https://openaccess.thecvf.com/content/CVPR2024/html/Gong_LLMs_are_Good_Sign_Language_Translators_CVPR_2024_paper.html), [SAGE](https://openaccess.thecvf.com/content/ICCV2025W/MSLR/html/Low_SAGE_Segment-Aware_Gloss-Free_Encoding_for_Token-Efficient_Sign_Language_Translation_ICCVW_2025_paper.html) |
| Generate signing or 3D motion | [SignAvatars](https://signavatars.github.io/), [Progressive Transformers](https://github.com/BenSaunders27/ProgressiveTransformersSLP), [SMPL-X](https://github.com/vchoutas/smplx) |
| Annotate video corpora | [ELAN](https://archive.mpi.nl/tla/elan), [Public DGS Corpus](https://www.sign-lang.uni-hamburg.de/dgs-korpus/public-dgs-corpus.html) |

## What is Sign Language AI?

**Sign Language Processing (SLP)** is the broader field of computational methods for analysing, understanding, translating, searching, and generating signed languages. It combines computer vision, sequence modelling, natural language processing, linguistics, multimodal learning, motion modelling, and human-computer interaction.

A few distinctions matter:

- **Sign language is language, not pantomime.** Handshape and movement are important, but so are location, orientation, facial expression, mouthings, torso movement, gaze, and spatial relationships.
- **There is no universal sign language.** ASL, BSL, DGS, LSF, ISL, LSA, RSL, and other signed languages are distinct languages. Similar-looking signs do not guarantee equivalent meaning.
- **Glosses are annotations, not a universal written form.** A gloss sequence can be useful for supervision, but it does not fully represent the simultaneous and spatial structure of signing.
- **Recognition is not translation.** Predicting a gloss or a word label is different from translating a continuous signed utterance into a grammatically appropriate spoken-language sentence.
- **Production is not word substitution.** A text-to-sign system must generate a linguistically valid signed utterance, including timing, co-articulation, non-manual features, and natural transitions.

## Task taxonomy

| Task | Input → output | Typical applications |
|---|---|---|
| Isolated Sign Language Recognition (ISLR) | A trimmed sign clip → sign/gloss class | Vocabulary lookup, controlled recognition benchmarks |
| Continuous Sign Language Recognition (CSLR) | Continuous signing video → gloss sequence or temporally aligned signs | Corpus transcription, sign spotting, assistive interfaces |
| Sign Language Translation (SLT) | Continuous signing video → spoken-language text | Search, captioning, communication support |
| Sign Language Production / Generation | Spoken-language text, glosses, or notation → signed pose, animation, or video | Avatars, educational content, information access |
| Fingerspelling Recognition | Hand video sequence → letter sequence or fingerspelled word | Names, places, loan words, lexical gaps |
| Sign Spotting and Segmentation | Long video → temporal boundaries of signs or phrases | Indexing, annotation assistance, corpus construction |
| Sign Retrieval | Text, gloss, or sign video → matching sign clips | Sign dictionaries and corpus search |
| Sign Understanding / QA | Signed video plus a question → answer or structured interpretation | Video understanding and interactive systems |
| Sign-to-Speech / Speech-to-Sign | Signed video ↔ spoken audio/text, often through intermediate representations | Multimodal communication interfaces |

## Research landscape

### 1. Visual representations

Most camera-based systems use one or more of the following representations:

- **RGB video:** preserves appearance, clothing, background, facial information, and fine visual cues; computationally expensive and sensitive to domain shift.
- **2D/3D keypoints:** compact representations of hands, face, and body; easier to model temporally, but dependent on pose-estimation quality and can discard appearance cues.
- **Depth and multi-view video:** can help recover spatial structure and reduce ambiguity, but requires specialised capture setups.
- **Hand/body meshes:** representations such as MANO and SMPL-X support detailed motion modelling and avatar generation; licensing and reconstruction quality must be checked.
- **Hybrid multimodal inputs:** combine RGB, pose, optical flow, depth, face, mouthings, and text or audio context.

For sign language, a hand-only representation is usually insufficient. A practical pipeline should preserve both hands, face, upper body, and temporal context wherever the task requires them.

### 2. Model families

- **CNNs and 3D CNNs:** useful visual feature extractors and historical baselines for short clips and spatio-temporal modelling.
- **RNNs, LSTMs, and CTC:** sequence modelling approaches used in continuous recognition and alignment.
- **Graph Convolutional Networks:** model relationships between body and hand joints as a structured skeleton.
- **Transformers:** support long-range temporal context, multimodal fusion, and sequence-to-sequence translation.
- **Self-supervised and contrastive learning:** use large unlabelled or weakly aligned video collections to reduce dependence on expensive gloss annotation. Examples include SignBERT+ and SignCLIP.
- **Gloss-free translation:** maps visual signing to spoken-language text without requiring a complete gloss sequence. Discrete visual tokenisation and segment-aware encoders are active directions.
- **Vision-language models and LLM-assisted systems:** connect visual sign representations to language models. They can improve text generation and semantic reasoning, but do not automatically solve sign-language perception or linguistic fidelity.
- **Generative motion models:** produce pose sequences, meshes, or avatar animation. Evaluation must consider linguistic correctness, not just visual realism.

### 3. Notable directions

- **SignBERT+** explores hand-model-aware self-supervised pre-training for sign language understanding.
- **SignCLIP** aligns sign videos and spoken-language text in a shared embedding space using multilingual dictionary data.
- **SignLLM** converts visual signing into discrete sign tokens and aligns them with language representations so an off-the-shelf LLM can perform translation.
- **SAGE** uses segment-aware, gloss-free visual tokenisation to reduce sequence length and memory cost.
- **SignAvatars** provides large-scale 3D holistic motion annotations and a benchmark for sign-language motion production.
- **Modern sign segmentation** is moving toward pose-based CNN/Transformer systems that predict sign and phrase boundaries and export annotations for corpus workflows.

These methods solve different parts of the problem. A strong result on isolated sign classification does not establish reliable continuous translation or real-world interpretation.

## Selected papers and surveys

The list below prioritises papers that provide methods, benchmarks, datasets, or critical analysis. It is not intended to be an exhaustive bibliography.

### 2026 — current surveys, data, and evaluation

- **Machine learning in sign language: A comprehensive analysis and trend survey** (Computer Science Review, 2026). Reviews recognition and translation methods, datasets, metrics, and current challenges. [Paper](https://doi.org/10.1016/j.cosrev.2026.100895)
- **Sign Language Recognition and Translation Methods: a Survey** (Journal of Beijing University of Technology, 2026). Reviews datasets and single-/multi-modal recognition and translation methods. [Paper](https://doi.org/10.11936/bjutxb2026010003)
- **Transformers for sign language processing: A survey of spatio-temporal modeling approaches, challenges, and research gaps** (2026). [Paper](https://doi.org/10.1016/j.iswa.2026.200723)
- **Critical analysis of datasets for sign language translation** (Frontiers in Artificial Intelligence, 2026). Examines dataset overlap and the risk of inflated benchmark results; recommends broader data and stronger evaluation protocols. [Paper](https://doi.org/10.3389/frai.2026.1743223)
- **A Critical Study of Automatic Evaluation in Sign Language Translation** (LREC 2026). Analyses lexical metrics and LLM-based evaluators, including paraphrase and hallucination sensitivity. [Paper](https://aclanthology.org/2026.lrec-1.749/)
- **Towards equitable artificial intelligence for deaf and hard of hearing (DHH) and disabled communities: ethical challenges and co-development** (AI and Ethics, 2026). [Paper](https://doi.org/10.1007/s43681-026-01230-z)
- **A Comparative Framework for Formal Representation Strategies in Sign Language Avatar Systems** (Technologies, 2026). Compares notation-driven, writing-driven, and keypoint/AI avatar pipelines. [Paper](https://doi.org/10.3390/technologies14050303)
- **Leveraging Large Language Models for Accurate Sign Language Translation in Low-Resource Scenarios** (ECAI proceedings, online 2026). Introduces AulSign, using dynamic prompting and in-context learning for low-resource SLT. [Paper](https://doi.org/10.3233/FAIA251315)

### 2025 — gloss-free translation and model efficiency

- **Deep learning pathways for automatic sign language processing** (Pattern Recognition, 2025). Survey of recognition, translation, and production architectures. [Paper](https://doi.org/10.1016/j.patcog.2025.111475)
- **Gloss-free Sign Language Translation: An unbiased evaluation of progress in the field** (Computer Vision and Image Understanding, 2025). Studies whether reported gains reflect new methods or differences in backbones, training, and evaluation. [Paper](https://doi.org/10.1016/j.cviu.2025.104498)
- **SAGE: Segment-Aware Gloss-Free Encoding for Token-Efficient Sign Language Translation** (ICCV Workshops, 2025). Segment-aware visual tokenisation reduces sequence length and memory requirements. [Paper](https://openaccess.thecvf.com/content/ICCV2025W/MSLR/html/Low_SAGE_Segment-Aware_Gloss-Free_Encoding_for_Token-Efficient_Sign_Language_Translation_ICCVW_2025_paper.html)
- **CASL-W60: A word-level dataset for central African sign language recognition** (Data in Brief, 2025). [Paper](https://doi.org/10.1016/j.dib.2025.111790)

### 2024 — multimodal representations, LLMs, and 3D motion

- **SignCLIP: Connecting Text and Sign Language by Contrastive Learning** (EMNLP, 2024). Learns a shared embedding space for sign videos and spoken-language text; pre-trained using SpreadTheSign data. [Paper](https://aclanthology.org/2024.emnlp-main.518/)
- **LLMs are Good Sign Language Translators** (CVPR, 2024). Introduces SignLLM, a framework that converts visual signs into discrete tokens and aligns them with language representations. [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Gong_LLMs_are_Good_Sign_Language_Translators_CVPR_2024_paper.html)
- **SignAvatars: A Large-scale 3D Sign Language Holistic Motion Dataset and Benchmark** (ECCV, 2024). Provides 70K motion sequences and 8.34M 3D holistic annotations. [Project](https://signavatars.github.io/) · [Code](https://github.com/ZhengdiYu/SignAvatars) · [Paper](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/653_ECCV_2024_paper.php)
- **SignBLEU: Automatic Evaluation of Multi-channel Sign Language Translation** (LREC-COLING, 2024). Proposes a metric designed to account for multiple concurrent sign channels. [Paper](https://aclanthology.org/2024.lrec-main.1289/)
- **iSign: A Benchmark for Indian Sign Language Processing** (Findings of ACL, 2024). Introduces video/text and pose/text tasks and an ISL-English benchmark with more than 118K video-sentence/phrase pairs. [Paper](https://aclanthology.org/2024.findings-acl.643/) · [Project and data](https://exploration-lab.github.io/iSign/)
- **A review of deep learning-based approaches to sign language processing** (2024). Surveys recognition, translation, generation, datasets, and LLM-based approaches. [Paper](https://doi.org/10.1080/01691864.2024.2442721)

### 2023 and foundational work

- **SignBERT+: Hand-Model-Aware Self-Supervised Pre-Training for Sign Language Understanding** (IEEE TPAMI, 2023). [Paper](https://doi.org/10.1109/TPAMI.2023.3269220)
- **Linguistically Motivated Sign Language Segmentation** (Findings of EMNLP, 2023). [Paper](https://aclanthology.org/2023.findings-emnlp.846/)
- **YouTube-ASL: A Large-Scale, Open-Domain American Sign Language-English Parallel Corpus** (2023). [Paper](https://arxiv.org/abs/2306.15162) · [Dataset information](https://github.com/google-research/google-research/tree/master/youtube_asl)
- **Open-Domain Sign Language Translation Learned from Online Video** (EMNLP, 2022). Introduces OpenASL and gloss-free learning methods. [Paper](https://aclanthology.org/2022.emnlp-main.427/)
- **How2Sign: A Large-scale Multimodal Dataset for Continuous American Sign Language** (CVPR, 2021). [Paper and dataset](https://how2sign.github.io/)
- **Progressive Transformers for End-to-End Sign Language Production** (ECCV, 2020). Generates continuous 3D sign pose sequences from spoken-language text. [Paper](https://www.ecva.net/papers/eccv_2020/papers_ECCV/html/1430_ECCV_2020_paper.php) · [Code](https://github.com/BenSaunders27/ProgressiveTransformersSLP)
- **Neural Sign Language Translation** (CVPR, 2018). A foundational sequence-to-sequence SLT paper using PHOENIX14T. [Dataset and paper reference](https://www-i6.informatik.rwth-aachen.de/~koller/RWTH-PHOENIX-2014-T/)

## Datasets and corpora

Dataset choice determines what a model can learn and what claims can be supported. Always record the sign language, domain, signer count, annotation type, capture conditions, split policy, access terms, and known limitations.

| Dataset / corpus | Language and task | Scale / useful properties | Access and caveats |
|---|---|---|---|
| [PHOENIX14T](https://www-i6.informatik.rwth-aachen.de/~koller/RWTH-PHOENIX-2014-T/) | DGS ↔ German; continuous recognition and translation | 8,257 sentence pairs from broadcast weather forecasts; a widely used baseline | Controlled, narrow domain. A 2026 dataset analysis reports train/test content overlap that can inflate BLEU; do not treat it as proof of generalisation. |
| [CSL-Daily](https://ustc-slr.github.io/datasets/2021_csl_daily/) | Chinese Sign Language ↔ Mandarin; continuous SLT | About 20.6K daily-life sentences with spoken-language translations and gloss annotations | Research access requires a signed release agreement. |
| [How2Sign](https://how2sign.github.io/) | ASL ↔ English; continuous SLT and multimodal learning | More than 80 hours; multi-view RGB, depth, 2D/3D pose subset, glosses, and English translations | Published for research use under CC BY-NC 4.0; check the dataset page for current download and modality availability. |
| [OpenASL](https://github.com/chevalierNoir/OpenASL) | ASL ↔ English; in-the-wild SLT | 288 hours of real-world videos from 200+ signers across news and vlog domains | Video provenance and access conditions matter; follow the repository and source-platform terms. |
| [YouTube-ASL](https://github.com/google-research/google-research/tree/master/youtube_asl) | ASL ↔ English; open-domain SLT | 11,093 videos, 984 hours, and 610K+ English captions; filtered with Deaf annotators | Dataset release provides video IDs and annotations; videos remain hosted by YouTube and are subject to platform and creator terms. |
| [MS-ASL](https://www.microsoft.com/en-us/research/project/ms-asl/) | ASL; isolated sign recognition | 25,513 annotated videos, 1,000 classes, 222 signers; signer-independent evaluation | Strong large-vocabulary ISLR benchmark; still isolated-sign recognition, not sentence translation. Review its dataset terms. |
| [WLASL](https://dxli94.github.io/WLASL/) | ASL; isolated sign recognition | 21,083 videos covering 2,000 word classes and 119 signers | Useful for large-vocabulary recognition; check current download instructions and original video rights. |
| [AUTSL](https://cvml.ankara.edu.tr/datasets/) | Turkish Sign Language; isolated recognition | 38,336 samples, 226 signs, 43 signers; RGB, depth, and skeleton data | Includes varied backgrounds and recording conditions; use official benchmark splits and access terms. |
| [BSL-1K](https://www.robots.ox.ac.uk/~vgg/research/bsl1k/) | British Sign Language; continuous sign spotting and recognition | 1,000 hours of broadcast video; weak subtitle alignment and a 1,000-sign vocabulary | Weak alignment is not equivalent to manual sentence-level ground truth. See the expanded [BOBSL](https://www.robots.ox.ac.uk/~vgg/data/bobsl/) resource. |
| [BOBSL](https://www.robots.ox.ac.uk/~vgg/data/bobsl/) | BSL; ISLR, CSLR, SLT, fingerspelling, and subtitle alignment | 1,400+ hours, 1.2M sentences, 37 signers; 2026 FS23K release lists 133K temporal boundaries and 23K fingerspelled words | Access is restricted and requires a BBC terms-of-use agreement. Some annotations/features have separate access conditions. |
| [iSign](https://exploration-lab.github.io/iSign/) | Indian Sign Language ↔ English; video/pose/text tasks | More than 118K video-sentence/phrase pairs; includes SignVideo2Text, SignPose2Text, Text2Pose, word prediction, and sign semantics | One of the most useful ISL research entry points; consult the project page for data and model terms. |
| [INCLUDE](https://github.com/AI4Bharat/INCLUDE) | Indian Sign Language; isolated recognition | 4,287 videos, 263 sign classes, 7 signers | Small signer pool; use as a focused ISLR benchmark, not as evidence of broad ISL coverage. |
| [LSA-T](https://midusi.github.io/lsa-t/) | Argentinian Sign Language ↔ Spanish; continuous SLT | About 22 hours; current release lists 8,459 clips, subtitles, and signer keypoints. The paper version describes 14,880 clips and 103 signers. | The project page distinguishes the paper corpus from the current release; cite the exact version used. |
| [LSA64](https://midusi.github.io/resources/) | Argentinian Sign Language; isolated recognition | 3,200 videos of 64 signs performed by 10 signers | Useful small-scale baseline; limited vocabulary and signer diversity. |
| [Public DGS Corpus](https://www.sign-lang.uni-hamburg.de/dgs-korpus/public-dgs-corpus.html) | German Sign Language; corpus linguistics and continuous signing | Public portals expose 50+ hours selected from a corpus of roughly 560 hours | Valuable for linguistic and community-facing work; access and annotation conditions differ by portal. |
| [SignAvatars](https://signavatars.github.io/) | Multi-source sign motion; 3D recognition and production | 70K motion sequences, 153 signers, and 8.34M 3D holistic annotations; includes body, hands, face, and multiple prompt types | A motion/mesh resource and benchmark; verify source subsets and dataset terms before reuse. |
| [SpreadTheSign](https://www.spreadthesign.com/) | Multilingual sign dictionary resource | SignCLIP reports pre-training on roughly 500K clips across up to 44 sign languages | Dictionary clips are useful for retrieval and representation learning, but are not a sentence-aligned translation corpus. Check terms before downloading or training. |
| [Moroccan Sign Language dataset](https://doi.org/10.1016/j.dib.2025.112395) | Moroccan Sign Language; isolated recognition | 2,199 word-level videos from 9 signers | A useful low-resource addition; see the linked paper and Mendeley Data record for access and licensing. |
| [CASL-W60](https://doi.org/10.1016/j.dib.2025.111790) | Central African Sign Language; isolated recognition | 60 word classes recorded from 19 volunteers | Small word-level dataset; useful for exploring underrepresented language resources, not full continuous translation. |

### Dataset selection checklist

Before training, ask:

1. Is the target a specific signed language and regional variety, rather than a generic “sign” category?
2. Does the corpus contain isolated signs, continuous signing, sentence translations, glosses, pose, or non-manual annotations?
3. Are train, validation, and test splits signer-independent? Are videos from the same source or broadcast repeated across splits?
4. How many signers, recording environments, camera views, and demographic groups are represented?
5. Are facial expression, mouthings, gaze, body posture, and both hands captured at sufficient resolution?
6. Are the videos, annotations, and derived pose data legally usable for the intended research or product?
7. Can results be compared fairly with published baselines using the same data version and evaluation script?

## Open-source tools and engineering resources

| Tool / project | What it is useful for | Link |
|---|---|---|
| Sign Language Processing — datasets | TensorFlow Datasets loaders and unified access patterns for multiple sign-language datasets | [GitHub](https://github.com/sign-language-processing/datasets) |
| Pose Format | Portable `.pose` representation with Python and JavaScript readers/writers for pose sequences | [GitHub](https://github.com/sign-language-processing/pose) |
| Sign Language Segmentation | Pose-based sign and phrase segmentation; the 2026 release documents a CNN + RoPE Transformer model and ELAN export | [GitHub](https://github.com/sign-language-processing/segmentation) |
| ELAN | Multi-tier, time-aligned annotation of video and audio; widely used in sign-language corpus work | [Official documentation](https://www.mpi.nl/tools/elan/docs/manual/Pref_Introduction.html) |
| MediaPipe Hand Landmarker | 21 hand landmarks, handedness, image/world coordinates, and video/live-stream inference | [Official docs](https://developers.google.com/edge/mediapipe/solutions/vision/hand_landmarker) |
| MediaPipe Pose Landmarker | 33 body landmarks in image and 3D world coordinates | [Official docs](https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker) |
| OpenPose | Multi-person body, face, hand, and foot keypoint estimation | [GitHub](https://github.com/CMU-Perceptual-Computing-Lab/openpose) |
| MMPose | PyTorch toolkit for 2D/3D human pose, hand, face, and whole-body estimation | [GitHub](https://github.com/open-mmlab/mmpose) |
| SMPL-X | Parametric 3D model of body, face, and hands; useful for holistic motion and avatar research | [GitHub](https://github.com/vchoutas/smplx) |
| MANO | Parametric 3D hand model often used in hand-pose and motion research | [Project](https://mano.is.tue.mpg.de/) |
| HamNoSys | Hamburg Sign Language Notation System; phonetic transcription and avatar-control research | [Official site](https://www.sign-lang.uni-hamburg.de/hamnosys/) |
| Sutton SignWriting | Writing system and digital resources for representing signed languages | [Official site](https://www.signwriting.org/) |
| Progressive Transformers SLP | Research implementation for text-to-continuous-3D-pose sign production | [GitHub](https://github.com/BenSaunders27/ProgressiveTransformersSLP) |
| SignWriting translation | Research code for spoken-to-signed translation using SignWriting | [GitHub](https://github.com/sign-language-processing/signwriting-translation) |

**Important:** pose estimators are generic vision components, not sign-language understanding systems. Landmark confidence, occlusion, hand swaps, facial detail, camera angle, and temporal jitter can all damage downstream linguistic interpretation. Benchmark the complete pipeline, not only the pose model.

## Evaluation and benchmarking

No single metric captures sign-language understanding. Report task-appropriate automatic metrics together with signer-aware splits, qualitative error analysis, and human assessment by fluent signers.

| Task | Common metrics / checks | What to report |
|---|---|---|
| ISLR | Top-1/top-5 accuracy, macro-F1, per-class recall | Signer-independent results, class balance, confusion matrix, and signer-level breakdown |
| CSLR | Word Error Rate (WER), gloss edit distance, boundary F1/IoU | Gloss conventions, segmentation policy, signer split, and insertion/deletion/substitution errors |
| SLT | BLEU, chrF, ROUGE, BLEURT; SignBLEU where suitable annotations exist | Spoken-language references, language-specific tokenisation, paraphrase sensitivity, and human adequacy/fluency judgments |
| Sign retrieval | Recall@K, mAP, median rank | Query type, language, signer overlap, and cross-domain performance |
| Sign generation / avatars | Pose or mesh error, temporal smoothness, physical plausibility, back-translation, human intelligibility ratings | Manual and non-manual fidelity, co-articulation, timing, signer naturalness, and evaluation by Deaf signers |
| Real-time systems | End-to-end latency, FPS, memory, energy, dropped frames | Hardware, camera conditions, streaming protocol, and failure behaviour under occlusion or poor lighting |

### Evaluation cautions

- **BLEU is not linguistic understanding.** A system can obtain a favourable score by reproducing frequent or formulaic sentences while failing on unseen content.
- **Gloss metrics omit channels.** A gloss sequence may not represent facial grammar, mouthings, simultaneous signs, or spatial reference. [SignBLEU](https://aclanthology.org/2024.lrec-main.1289/) was proposed to better represent multiple channels when suitable annotations are available.
- **LLM judges are not ground truth.** They can reward fluent paraphrases or miss sign-specific semantic errors. The [LREC 2026 evaluation study](https://aclanthology.org/2026.lrec-1.749/) examines these limitations.
- **Signer leakage matters.** A random clip split can put the same signer, recording source, or repeated phrase in both train and test sets. Prefer signer-independent and source-aware evaluation.
- **Human evaluation is essential.** Include Deaf native/fluent signers and qualified language experts in the evaluation design, compensation, and interpretation of results.

## Practical project blueprint

A reproducible, responsible sign-language AI project can follow this sequence:

1. **Define the user and task.** Specify the signed language, regional variety, domain, direction of translation, latency target, and whether the system is for research, education, or a real service.
2. **Co-design with the community.** Involve Deaf signers, language experts, and intended users before choosing labels, interfaces, or success criteria.
3. **Audit the data.** Document consent, provenance, licences, signer diversity, recording conditions, annotation coverage, and restrictions on redistribution.
4. **Create leakage-resistant splits.** Separate signers and, where possible, source videos, sessions, and repeated phrases across train/validation/test.
5. **Build a transparent baseline.** Compare RGB-only, pose-only, and multimodal approaches. Keep a simple baseline before adding a large model or an LLM.
6. **Preserve linguistic information.** Model both hands, face, body, non-manual signals, timing, and context as required by the task. Do not treat glosses as a complete representation.
7. **Evaluate beyond one score.** Report task metrics, signer-independent results, latency, failure cases, and human judgments from fluent signers.
8. **Prepare for deployment.** Test lighting, occlusion, camera placement, motion blur, frame drops, device constraints, and uncertainty handling. Provide a clear fallback to a human interpreter or other accessible channel.
9. **Publish reproducibly.** Release code, configuration, preprocessing, evaluation scripts, model cards, and data statements whenever the relevant licences and consent allow it.

## Open research problems

1. **Low-resource coverage.** Many signed languages have little digitised data, and public corpora are unevenly distributed across regions and communities.
2. **Signer and domain generalisation.** Models often learn backgrounds, clothing, camera setups, or signer-specific habits rather than robust linguistic features.
3. **Non-manual grammar.** Facial expression, gaze, head movement, mouthings, and torso posture can carry grammatical and semantic information but are inconsistently annotated.
4. **Co-articulation and temporal segmentation.** Signs overlap and transition continuously; clean word boundaries are not always linguistically meaningful.
5. **Gloss-free learning.** Removing gloss requirements can reduce annotation cost, but robust alignment between visual signing and spoken-language meaning remains difficult.
6. **Multilingual and cross-lingual transfer.** Shared visual patterns do not imply shared lexicons or grammars. Transfer must be tested per language and community.
7. **Continuous conversation.** Most datasets and benchmarks do not fully capture turn-taking, interruptions, dialogue, discourse reference, and natural interaction.
8. **Sign generation quality.** Natural-looking avatars can still produce linguistically incorrect or unintelligible signing. Motion quality and language quality must be evaluated separately.
9. **Evaluation validity.** Repeated content, inconsistent preprocessing, and incompatible metrics can make benchmark comparisons misleading.
10. **Efficient deployment.** Real-time systems must balance frame rate, model size, latency, privacy, and recognition quality on consumer devices.
11. **Community governance.** Consent, data ownership, compensation, representation, and the right to refuse automated interpretation must be built into the research process.

## Ethics, accessibility, and deployment

- **Deaf-led design:** Deaf people are language users, experts, and stakeholders—not merely data sources or end users to consult at the end.
- **Informed consent and provenance:** signing videos contain identifiable faces and bodies. Record how data was collected, what uses were consented to, and whether derived pose/mesh data remains identifiable.
- **Respect language variation:** document dialects, regional variants, age groups, and community-specific vocabulary. Avoid presenting one dataset as representative of an entire language.
- **Respect licences:** this repository links to external papers, datasets, code, and media. Their terms are independent of this repository's licence. Never assume that public availability means commercial reuse or redistribution is allowed.
- **Avoid overstated claims:** a model trained on isolated vocabulary or broadcast clips is not automatically a real-time interpreter.
- **Human oversight in high-stakes settings:** medical, legal, emergency, and other consequential communication should not rely on an unvalidated automated system as a replacement for qualified interpreters.
- **Accessible product design:** provide clear confidence/uncertainty states, user control, privacy-conscious processing, and alternatives to camera-based interaction.

## How to contribute

Contributions are welcome: new papers, datasets, benchmarks, code, annotation tools, tutorials, replications, and carefully documented deployment reports.

### Contribution criteria

Please add resources that are directly relevant to sign-language research or engineering. Prefer primary sources (conference/journal papers, official dataset pages, and original code repositories). Avoid duplicate links, unverified performance claims, abandoned tutorials without context, and generic gesture-recognition projects that do not address signed-language structure.

For every dataset or tool, include as many of these fields as are available:

- Name and year
- Signed language(s) and spoken-language pair, if applicable
- Task(s): ISLR, CSLR, SLT, generation, retrieval, segmentation, etc.
- Scale: hours, clips, signers, classes, or annotations
- Modalities and annotation types
- Access and licence restrictions
- Original paper and official project/code link
- Known limitations or important evaluation notes

### Suggested entry format

```markdown
- **Resource name** (Year) — Language(s); task; one-sentence description.
  - Paper: [link]
  - Code / data: [link]
  - Access / licence: [terms or request process]
  - Notes: [scope, limitations, or benchmark details]
```

Please keep sections alphabetised where practical, place new work in the correct year, and update the “Last reviewed” date when the list is meaningfully checked.

## Citation and license

If this repository is useful in your research or engineering work, please cite or link to the repository and cite the original papers and datasets that you use.

```bibtex
@misc{ai_for_sign_language,
  title        = {Sign Language AI: Research and Engineering Map},
  author       = {Alexey Prikhodko},
  year         = {2026},
  howpublished = {\url{https://github.com/yayayru/AI-for-Sign-language}}
}
```

The repository is distributed under the [Apache License 2.0](LICENSE). This licence applies to the repository's own content; third-party papers, datasets, models, videos, and linked resources retain their respective licences and terms.

---

If this research map saves you time, consider giving the repository a ⭐ and sharing it with researchers, developers, and Deaf-led accessibility projects. Contributions that improve accuracy, coverage, and practical usefulness are especially welcome.
