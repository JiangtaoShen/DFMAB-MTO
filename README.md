# DFMAB-MTO

**Dual-Feedback Multi-Armed Bandit for Expensive Multitask Optimization**

DFMAB-MTO is a surrogate-assisted algorithm for expensive multitask optimization, in which several related
optimization tasks are solved together under a small budget of function evaluations.

## Status

This repository accompanies a paper that is currently in preparation. The source code, the experiment
scripts and the result data will be released here when the paper is published.

## Planned contents

```
DFMAB-MTO/
├── dfmab_mto/      # algorithm implementation and the AUV shape design problem
├── experiments/    # scripts that reproduce the experiments of the paper
├── figures/        # scripts that regenerate the figures and tables of the paper
└── data/           # result summaries used in the paper
```

## Requirements

- Python 3.10 or later
- [DDMTOLab](https://github.com/JiangtaoShen/DDMTOLab) (`pip install ddmtolab`), which provides the
  benchmark problems, the compared algorithms and the experiment infrastructure

## Citation

Citation information will be added when the paper is published.

## License

This project is released under the [MIT License](LICENSE).
