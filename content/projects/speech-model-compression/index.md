---
title: 'Compressing Speech Foundation Model for ASR'
date: '2024-12-01'
summary: 'May 2024 to Dec 2024. Industry-sponsored research project.'
show_date: false
reading_time: false
---

**May 2024 to Dec 2024**

Industry-sponsored research project.

<!--more-->

- Pre-trained a 313M-parameter BEST-RQ model from scratch on 60k hours of Libri-Light. Fixing the masking-ratio bottleneck helped cut SUPERB ASR benchmark WER from about 37% to 3.96%.
- Distilled it to 175M parameters (56%) with STaR, my ICASSP 2024 method, at 4.68% WER, within the 1.0%p degradation target.
