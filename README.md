**English** · [Русский](README.ru.md)

# Maksim Kleshchenok

I build ML services and tools for measuring how well they work. My background is in optical metrology at ITMO University. I still start with the same question when I optimize software. **What did we measure, and did the output stay correct?**

[LinkedIn](https://www.linkedin.com/in/kleshchenok/) · [Research on ORCID](https://orcid.org/0000-0003-1787-214X)

## Three changes you can inspect

- **Japanese text processing.** I changed how [Sudachi.rs looks up words](https://github.com/WorksApplications/sudachi.rs/pull/348). With the full dictionary, median time for 16,000 sentences fell from **197.5 to 180.5 ms** across 31 runs on an Apple M4 Max. The tokenizer produced identical output.
- **GPU performance.** I extended [hotkernel](https://github.com/gulldan/hotkernel) to catch kernels that return the wrong shape or data type. A faster kernel can still make the model slower, so [the same tool now compares complete model runs](https://github.com/gulldan/hotkernel/pull/12).
- **AI agents.** A service could explain why a request failed, but the caller lost the details. I fixed both the [gRPC server](https://github.com/a2aproject/a2a-rs/pull/515) and [client](https://github.com/a2aproject/a2a-rs/pull/508) in the Agent2Agent Rust SDK.

## Tools and team projects

| Project | What to look at |
| --- | --- |
| [udlex](https://github.com/gulldan/udlex) | A Rust library that maps words to dictionary forms. [Dictionaries for 224 languages](https://github.com/gulldan/udlex/releases/tag/v1.1.0) and [benchmark data](https://github.com/gulldan/udlex/tree/main/benchmarks). |
| [Nornickel AI Hackathon](https://github.com/gulldan/nornickel-ai-hackathon-2026) | Our team built an assistant that ranks research ideas. In the [demo](https://github.com/gulldan/nornickel-ai-hackathon-2026/blob/master/docs/product/presentation/demo.webm), an expert can trace a suggestion back to a source passage. |
| [GameDevAI](https://github.com/gulldan/gamedevai2025) | Our team's [image-to-3D prototype](https://github.com/gulldan/gamedevai2025/blob/master/demo/2_image_promt.mp4) won the 3D generation track in 2025. |
| [DataCon](https://github.com/gulldan/datacon2025hack) | Our team reported a negative result. None of 814 candidates met all 13 screening criteria. [Presentation](https://github.com/gulldan/datacon2025hack/blob/master/pres_datacon2025.pdf) · [Checks](https://github.com/gulldan/datacon2025hack/tree/master/tests) |
| [FetalCare](https://github.com/gulldan/lct2025-kvadriceps-fetal-public) | Our hackathon prototype connects a monitor emulator to a clinician dashboard. [System design](https://github.com/gulldan/lct2025-kvadriceps-fetal-public/blob/master/docs/tech-doc.md) |

<a id="activity"></a>
<details>
<summary>GitHub activity</summary>

<!--START_SECTION:github-metrics-->
- Profile: [gulldan](https://github.com/gulldan)
- Repositories (public, owner, non-fork): [32](https://github.com/gulldan?tab=repositories)
- Stars (across owned public repos): 5
- Followers: 12
- Contributions (last 30 days): 1494
- PRs / Issues / Reviews (last 30 days): 69 / 5 / 0
- Top languages in owned repos: Jupyter Notebook (28%), HTML (27%), Go (16%), Python (14%), TypeScript (6%)
- Updated (UTC): 2026-12-25
<!--END_SECTION:github-metrics-->


</details>
