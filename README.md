# Hi, I'm Enhao Xu

Master's student in Electronic Information, focused on computer vision, remote-sensing data engineering, and LLM Agent evaluation.

I build data-intensive ML workflows and evaluate not only what appears to work, but also where an approach fails and what evidence is still missing.

## Selected Work

### [VERVE — Agent Evaluation: Design & Negative Results](https://github.com/qqccc/verve-agent-evaluation)

- Studying whether locally plausible ranking edits genuinely improve end-to-end video-ordering utility.
- Auditing the full proposal-to-evaluation path, including information enrichment, candidate review, reproducibility checks, and decision-level outcomes.
- Treating negative findings as evidence: the current cross-task acceptance policy is not reliable enough for deployment and remains a negative baseline.
- Conducted a local-serving Qwen3-0.6B CUDA Graph versus eager experiment with predefined fallback criteria; eager remains the default because TTFT conditions did not fully pass.

### [Multi-source Remote Sensing Recovery Pipeline](https://github.com/qqccc/remote-sensing-recovery-pipeline)

- Built a long-term processing pipeline for global forest wind/fire disturbance analysis.
- Initial data scale: 1,956,756 pixels × 594 time steps.
- Final high-quality analysis set: 733,653 pixels.
- Used chunking, checkpoint/resume, QC, and reproducible processing workflows.

### Multimodal Emotion Prediction and Robustness Evaluation

- National Third Prize, 23rd “Huawei Cup” China Graduate Mathematical Modeling Contest.
- Built a multimodal workflow for text, audio, and visual information under missing-modality settings.

## Research

### GeoCrown

- Co-first author and first-listed author on an IJAEOG manuscript.
- Forest annotation dataset covering canopy masks, treetop points, and individual crown polygons.
- The Zenodo dataset is deposited with restricted access and will be released publicly after journal acceptance.

## Interests

Python · PyTorch · Computer Vision · Remote Sensing · Data Engineering · LLM Agents · Evaluation · Reproducible Experiments
