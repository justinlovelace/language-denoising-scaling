# Language Denoising Objectives Extend the Value of Limited Data

[![arXiv](https://img.shields.io/badge/arXiv-2612.16107-b31b1b.svg)](https://arxiv.org/abs/2612.16107)

Official repository for the NeurIPS 2026 paper
[Language Denoising Objectives Extend the Value of Limited Data](https://arxiv.org/abs/2612.16107).

> **Code coming soon.** We are cleaning up the codebase for release.

## Overview

Causal language modeling (CLM) is prone to overfitting when training data is
repeated, which is increasingly common now that compute outpaces unique data.
We supplement CLM with denoising objectives such as span masking, which
resample the corruption on every pass, so the model never sees the same
example twice.

<p align="center">
  <img src="assets/objectives.png" width="100%" alt="The same input sentence under four training objectives at epoch 1 and epoch N: causal LM repeats the identical sequence, while fill-in-the-middle, span masking, and mixture-of-denoisers move masked spans to the end and resample the masks every epoch.">
</p>

In a scaling study across model sizes, unique data budgets, and repetition
counts, we find that this drop-in change:

- cuts the overfitting penalty of repetition nearly in half, at negligible cost
  to single-epoch training;
- lets models train for more epochs on the same data and reach a lower loss
  than CLM alone;
- carries over to downstream math reasoning when a small domain corpus is
  repeated during pretraining or midtraining.

## Related work

This repository builds on our earlier work, *Prescriptive Scaling Laws for Data
Constrained Training* (COLM 2026;
[paper](https://arxiv.org/abs/2605.01640),
[code](https://github.com/justinlovelace/data-constrained-scaling)), which
introduced the scaling law for CLM that we extend here.

## Citation

```bibtex
@inproceedings{
lovelace2026language,
title={Language Denoising Objectives Extend the Value of Limited Data},
author={Justin Lovelace and Christian Belardi and Srivatsa R Kundurthy and Shriya Sudhakar and Kilian Q Weinberger},
booktitle={The Fortieth Annual Conference on Neural Information Processing Systems},
year={2026},
url={https://arxiv.org/abs/2612.16107}
}
```

If you use the scaling law itself, please also cite the earlier work:

```bibtex
@inproceedings{
lovelace2026prescriptive,
title={Prescriptive Scaling Laws for Data Constrained Training},
author={Justin Lovelace and Christian Belardi and Srivatsa R Kundurthy and Shriya Sudhakar and Kilian Q Weinberger},
booktitle={Third Conference on Language Modeling},
year={2026},
url={https://arxiv.org/abs/2605.01640}
}
```

## License

Released under the [MIT License](LICENSE).
