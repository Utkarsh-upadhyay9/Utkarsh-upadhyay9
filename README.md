### Hi, I'm Utkarsh

CS (AI) junior at Mississippi State University. I do ML research on wireless networks (3 IEEE papers) and currently run open-weight LLMs on a dual NVIDIA DGX Spark for biology work. Looking for Summer 2027 ML / SWE internships.

**Links and demos**

| Project | Live | Code |
|---|---|---|
| Rust Limit Order Book and Matching Engine (21.6M orders/sec, verified against Kraken's live book) | [rust-orderbook-live.fly.dev](https://rust-orderbook-live.fly.dev) | [rust-orderbook](https://github.com/Utkarsh-upadhyay9/rust-orderbook) |
| Peekproof: A/B testing library checked against simulations (checking results 100 times gives 36.7% false positives with a standard test, 1.3% with its always-valid test) | [Demo](https://utkarsh-upadhyay9.github.io/peekproof/) | [peekproof](https://github.com/Utkarsh-upadhyay9/peekproof) |
| Lip Reader: speech from silent video, runs in your browser | [Demo](https://utkarsh-upadhyay9.github.io/Lip-Reader-and-Sentiment-Analyzer/) | [Lip-Reader-and-Sentiment-Analyzer](https://github.com/Utkarsh-upadhyay9/Lip-Reader-and-Sentiment-Analyzer.git) |
| CoachableFC: self-play RL football with an LLM coach | [Play it](https://utkarsh-upadhyay9.github.io/CoachableFC/) | [CoachableFC](https://github.com/Utkarsh-upadhyay9/CoachableFC) |
| SQLforge: plain-English questions to checked SQL (87.3% on a 300-question Spider sample with a free 7B model) | [Demo](https://sqlforge-2dhw.onrender.com) | [sqlforge](https://github.com/Utkarsh-upadhyay9/sqlforge) |
| RAG Customer Support Chatbot | [Live app](https://utkarsh-95-rag-support-chatbot.hf.space/) | [Hugging Face Space](https://huggingface.co/spaces/utkarsh-95/rag-support-chatbot) |
| Neural Market Microstructure Predictor | [Live page](https://utkarsh-upadhyay9.github.io/Neural-Market-Microstructure-Predictor/) | [Neural-Market-Microstructure-Predictor](https://github.com/Utkarsh-upadhyay9/Neural-Market-Microstructure-Predictor) |
| Jamming detection xApp for O-RAN | (Refer to Publications) | [Jamming_Detection_xapp](https://github.com/Utkarsh-upadhyay9/Jamming_Detection_xapp) |
| Jamming detection dataset | (Refer to Publications) | [Ensemble_ML_Jamming_detection_dataset](https://github.com/Utkarsh-upadhyay9/Ensemble_ML_Jamming_detection_dataset) |
| Hybrid actor DRL for secrecy optimization (paper code) | (Refer to Publications) | [jsac_llm](https://github.com/Utkarsh-upadhyay9/jsac_llm) |

More repos: [Gengo](https://github.com/Utkarsh-upadhyay9/Gengo), [Coverage-Compass](https://github.com/Utkarsh-upadhyay9/Coverage-Compass), [Traffic_predictor](https://github.com/Utkarsh-upadhyay9/Traffic_predictor), [skewerchess](https://github.com/Utkarsh-upadhyay9/skewerchess), [HackUTA_MSU](https://github.com/Utkarsh-upadhyay9/HackUTA_MSU)

**Publications and Papers** (full list on [Google Scholar](https://scholar.google.com/citations?user=TT1PkSgAAAAJ))

- An Ensemble Machine Learning-Enabled xApp for Multi-Class Jamming Detection in O-RAN. IEEE VTC2026-Fall.
- Secure and Privacy-Preserving ISAC in RIS-Aided IAB Networks with Delay Alignment Modulation. IEEE ICC 2026.
- Hybrid Actor DRL for Secrecy Optimization in RIS-Aided IAB Networks with DAM. IEEE ICC 2026.

**Open-source contributions**

| Project | PR | What it fixes |
|---|---|---|
| Bloomberg pytest-memray | [#216](https://github.com/bloomberg/pytest-memray/pull/216) | The memory histogram in the test summary dropped the test with the largest allocation (issue #214, found and reported by me) |
| Bloomberg pytest-memray | [#217](https://github.com/bloomberg/pytest-memray/pull/217) | Memory limits and reports printed `1024.0KiB` instead of `1.0MiB` just under a unit boundary (issue #215, found and reported by me) |
| Databricks SDK for Python | [issue #1670](https://github.com/databricks/databricks-sdk-py/issues/1670) | Root-caused retry logic that sleeps after the final attempt, so a 90s timeout can block for 121s (Databricks takes fixes via issues only) |
| Bloomberg Memray | [#1130](https://github.com/bloomberg/memray/pull/1130) | Sizes just below a unit boundary were printed as `1000.000MB` instead of `1.000GB` in `stats`, `summary`, `tree` and live mode (issue #1129, found and reported by me) |
| NVIDIA Warp | [#2495](https://github.com/NVIDIA/warp/pull/2495) | Iterating over a multi-dimensional `wp.array` crashed after the last row; empty end-of-dimension views now report zero capacity (issue #2494, found and reported by me) |
| Lightning AI torchmetrics | [#3704](https://github.com/Lightning-AI/torchmetrics/pull/3704) | `AdjustedMutualInfoScore` scored identical partitions as 0 (or crashed) in limit cases; now matches scikit-learn (issue #3495) |
| Lightning AI torchmetrics | [#3706](https://github.com/Lightning-AI/torchmetrics/pull/3706) ✅ approved | `SpearmanCorrCoef` returned 0 instead of NaN for constant inputs and never reached exactly 1; now matches SciPy (issue #3705, found and reported by me); approved by a torchmetrics maintainer |
| deepset Haystack | [#14054](https://github.com/deepset-ai/haystack/pull/14054) | `DocumentSplitter` passage mode ignored CRLF blank lines, so Windows-style text never split; now splits like LF (issue #14053) |
| Meta PyTorch tensordict | [#3794](https://github.com/pytorch/tensordict/pull/3794) ✅ merged | Writes to a zarr-backed tensordict silently cut values that did not fit; now they raise (issue #3742) |
| Meta PyTorch torchvision | [#9779](https://github.com/pytorch/vision/pull/9779) | Rotated box IoU was wrong for small boxes, e.g. in normalized coordinates a box against itself gave 1/3 or 0 (issue #9775) |
| Intel LLVM (SYCL runtime) | [#24001](https://github.com/intel/llvm/pull/24001) ✅ merged | Two Coverity copy-instead-of-move findings in the SYCL runtime; approved and merged by Intel engineers |
| Intel SVS for PostgreSQL | [#119](https://github.com/intel/SVS-Extension-for-PostgreSQL/pull/119) | Test coverage for the `shared_preload_libraries` hint (issue #116) |
| Datadog | [#1027](https://github.com/DataDog/datadogpy/pull/1027) | `parse_date` leaked debug `print()` output to stdout on every epoch-timestamp parse and on invalid input (datadogpy) |
| Artefact NLPretext | [#326](https://github.com/artefactory/NLPretext/pull/326) | `remove_tokens_with_nonletters` and `remove_special_caracters_from_tokenslist` only matched ASCII, so accented words like café and tokens in other scripts were dropped; they now use Unicode letter and digit categories |
| Together AI Python SDK | [#490](https://github.com/togethercomputer/together-python/pull/490) | `convert_bytes` picked the unit before rounding, so sizes just under a boundary showed as `1024.0 KB` instead of `1.0 MB` in `together files list` |
| Together AI Python SDK | [#495](https://github.com/togethercomputer/together-python/pull/495) | `convert_unix_timestamp` formatted local time but added a `Z` (UTC) suffix, so the same timestamp showed different times in `together files list` depending on the machine's timezone |
| Sonatype Jake | [#171](https://github.com/sonatype-nexus-community/jake/pull/171) | `-t CONDA` split explicit package filenames on the first `-`, so `scikit-learn` was parsed as name `scikit`, version `learn`; filenames are now split from the right (issue #169) |
| Chroma | [#8069](https://github.com/chroma-core/chroma/pull/8069) | `SegmentLRUCache` kept every collection ever looked up in its LRU history and crashed evicting with the default `callback=None`; history now tracks only cached segments |
| Viam Python SDK | [#1327](https://github.com/viamrobotics/viam-python-sdk/pull/1327) | Sensor modules returning tuples (e.g. `{"accel": (x, y, z)}`) crashed `GetReadings`; tuples and any Mapping now encode like lists and dicts |
| Viam RDK | [#6871](https://github.com/viamrobotics/rdk/pull/6871) ✅ merged | Points inside rotated boxes were reported as outside, breaking `EncompassedBy` (issue #6769); approved and merged by a Viam engineer |
| Viam RDK | [#6872](https://github.com/viamrobotics/rdk/pull/6872) | Rotated capsules did not survive a URDF round trip (issue #6768); in review with a Viam maintainer |
| Viam RDK | [#6873](https://github.com/viamrobotics/rdk/pull/6873) | Teleop drove arms that were not part of the pipeline (issue #6812) |
| Netflix VMAF | [#1763](https://github.com/Netflix/vmaf/pull/1763) | `calculate_bd_rate` silently ignored a `min_metric`/`max_metric` bound of `0.0` and integrated over the full range |
| Netflix VMAF | [#1762](https://github.com/Netflix/vmaf/pull/1762) | `ListStats.moving_average` crashed (`IndexError`) whenever a clip had no more frames than the window, e.g. single-frame comparisons; now handles short and empty inputs with output for longer inputs unchanged |
| Netflix VMAF | [#1752](https://github.com/Netflix/vmaf/pull/1752), [#1753](https://github.com/Netflix/vmaf/pull/1753) | Out-of-bounds reads and writes in ADM and VIF on small frames (issue #1736); scores at normal sizes unchanged |
| Netflix Metaflow | [#3463](https://github.com/Netflix/metaflow/pull/3463) | Flows in the filesystem root were packaged as `low.py` instead of `flow.py` (issue #944) |
| Netflix Metaflow | [#3472](https://github.com/Netflix/metaflow/pull/3472) | A deploy-time value of the wrong type for `@trigger(event=...)` crashed with `TypeError` instead of a clear `ParameterFieldTypeMismatch` (issue #3471) |
| Toyota Research Institute dgp | [#176](https://github.com/TRI-ML/dgp/pull/176), [#177](https://github.com/TRI-ML/dgp/pull/177) | Mask transforms crashed on NumPy 1.24–1.26; fixed broken CI (protobuf gencode, Python setup, OpenCV 5) |
| Toyota Research Institute | [#47](https://github.com/TRI-ML/sequentialized_barnard_tests/pull/47) | Naive sequential Barnard's test baselines (issue #11) |
| QuEra Bloqade | [#1138](https://github.com/QuEraComputing/bloqade-analog/pull/1138), [#921](https://github.com/QuEraComputing/bloqade-circuit/pull/921) | `task_ir.show()` crash (issue #1034); Cirq lowering ignored qubit maps and inverses (issue #873) |
| Benchling app examples | [#35](https://github.com/benchling/app-examples-python/pull/35) | 5PL dose-response example reported the inflection point as EC50 |
| SambaNova AI Starter Kit | [#856](https://github.com/sambanova/ai-starter-kit/pull/856) | Unreachable `except` branch and broken log calls |

**Code reviews and bug reports**

| Project | Link | What happened |
|---|---|---|
| Meta PyTorch torchvision | [#9750 review](https://github.com/pytorch/vision/pull/9750) | Found that the CIoU fix still gave point boxes a ~5.9e5 gradient (inf in fp16); the author adopted my `_aspect_angle` fix in [3aa7a37](https://github.com/pytorch/vision/pull/9750/changes/3aa7a37359f33930564a2768b23aa9135c4c3796); I re-tested and approved it |
| Lightning AI torchmetrics | [#3544 review](https://github.com/Lightning-AI/torchmetrics/pull/3544) | Showed the negative-score fix still breaks shift invariance for constant scores |
| deepset Haystack | [#14037](https://github.com/deepset-ai/haystack/pull/14037), [#14046](https://github.com/deepset-ai/haystack/pull/14046), [#14052](https://github.com/deepset-ai/haystack/pull/14052) reviews | Edge-case testing of `DocumentSplitter` and `MarkdownHeaderSplitter` changes, checked against CommonMark; #14052 merged |
| deepset Haystack | [#14055](https://github.com/deepset-ai/haystack/issues/14055) | Reported headings inside HTML blocks being treated as section breaks; picked up by another contributor |
| Lightning AI torchmetrics | [#3705](https://github.com/Lightning-AI/torchmetrics/issues/3705) | Reported `SpearmanCorrCoef` returning 0 for constant inputs (fixed in #3706) |

**Research**

- Hybrid MLP-LLM actor in DDPG for secrecy optimization, IEEE ICC 2026 ([jsac_llm](https://github.com/Utkarsh-upadhyay9/jsac_llm))
- Secure ISAC in RIS-aided IAB networks, IEEE ICC 2026
- ML xApp for jamming detection in O-RAN, IEEE VTC2026-Fall ([dataset](https://github.com/Utkarsh-upadhyay9/Ensemble_ML_Jamming_detection_dataset))

**Contact:** [LinkedIn](https://linkedin.com/in/utkarshupadhyay95) · [Google Scholar](https://scholar.google.com/citations?user=TT1PkSgAAAAJ)
