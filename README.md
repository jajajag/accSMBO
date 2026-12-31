# SMAC v3 Project (accSMBO)

> Forked from [`automl/SMAC3`](https://github.com/automl/SMAC3) (`v0.8.0`) for study and development purposes.
> The ideas are provided by **Dr. Daning Cheng** and implemented by myself (**Hanping Zhang**).
> Only raw results will be shown until the final decision of the conference comes out.

Please refer to the original SMAC [Documentation](https://automl.github.io/SMAC3/) and the [Modification](#modification) section for more details.

## Modification

Following files have been modified:

### `data/`

- `dataset_1049_pc4.csv`
- `libsvm_rcv1_train`
- `libsvm_real-sim`

  We use `pc4`, `real-sim` and `rcv1` for testing. The dataset should be in csv format if it ends with `.csv`. Otherwise, we will see it as a libsvm format.

### `loss/`

- `pc4_loss.txt`
- `rcv1_loss.txt`
- `realsim_loss.txt`

  The loss file of each dataset. The loss file will be used to calculate the gradient.

### `results/`

- `fitting_loss_in_smbo/` — Loss curves predicted by gradient-based GPR in each iteration.
- `gpr_fitting_graph/` — Comparison of hyperboloid fitting of normal GPR and gradient-based GPR.
- `smac_comparison/` — A simple comparison between normal SMAC with RF and our gradient-based GPR.
- `raw_results/` — Original results of our experiment, which are used to draw the plots.

### `smac/epm/`

- `bayes_opt/` — Forked from `fmfn/BayesianOptimization`. Used for GP based SMAC.
- `gaussian_gradient_epm.py` — EPM for gradient-based Gaussian Process Regressor.
- `gaussian_process/` — Including self-implemented Gaussian Kernels and the gradient-based Gaussian Process Regressor.
- `hoag/` — Forked from `fabianp/hoag`. Used to calculate gradients of the loss.

### `smac/facade/`

- `oursmac_facade.py` — A simple class to initialize our modified SMAC.
- `smac_facade.py` — Add parameters `hoag`, `server` and `bayesian_optimization` to `SMAC` class.
  - **`hoag`**: Default value is `None`. It should be set to a subclass that inherits `AbstractHOAG`. The gradient-based GPR will be invoked if this value is not `None`.
  - **`server`**: Default value is `None`. It should be set to a `PS_SMAC` Server instance. The `PS_SMAC` will be invoked if this value is not `None`.
  - **`bayesian_optimization`**: Default value is `False`. If this flag is set to `True`, we will use `bayesian_optimization` instead of original RF based SMAC; however, if the `hoag` parameter is not `None`, this flag will be ignored.

### `smac/optimizer/`

- `smbo.py` — The main loop of SMBO process. Add PS-Lite server in the main BO loop and `hoag`, gradient-based GPR and `bayesian_optimization` in the `choose_next` function.

### `smac/pssmac/`

See `README.md` in `smac/pssmac/` for usage.

- `facade/` — Facades of the PS-Lite nodes, including the `abstract_facade` and related `scheduler_facade`, `server_facade` and `worker_facade`. Used to create complete scheduler/server/worker process.
- `ps/` — Implementations of parallel SMAC based on PS-Lite, which is an asynchronous parallel process based on Parameter Server architecture. `ps_smac.cc` is a C++ implementation of server/worker nodes. `abstract_ps` and its subclasses `server.py` and `worker.py` define the python nodes which pass the hyperparameters and runhistory to the PS-Lite using pipes.
- `tae/` — An abstract class for ta functions (model) and an instance for `LogisticRegression`.

### `smac/runhistory/`

- `runhistory.py` — Add a util function `get_history_for_config` to the `runhistory` class.

### `smac/stats/`

- `stats.py` — Modify the cutoff inside the class to avoid running forever.

### `smac/tae/`

- `execute_ta_customized.py` — Temporary ta function for `LogisticRegression`.

### `smac/utils/`

- `libsvm2sparse.py` — A util function to parse libsvm format data to sparse matrix.
- `util_funcs.py` — Add a util function `remove_same_values` in order to remove repeated lines in the runhistory passed from the main BO loop to `choose_next`.

## Citation

If you find this repository or the `accSMBO` method useful in your research, please cite:

```bibtex
@inproceedings{cheng2019accsmbo,
  title     = {Using Gradient Based Multikernel Gaussian Process and Meta-Acquisition Function to Accelerate SMBO},
  author    = {Cheng, Daning and Zhang, Hanping and Xia, Fen and Li, Shigang and Zhang, Yunquan},
  booktitle = {2019 IEEE 31st International Conference on Tools with Artificial Intelligence (ICTAI)},
  pages     = {440--447},
  year      = {2019},
  publisher = {IEEE}
}
```

## License

Copyright (C) 2016-2018 [ML4AAD Group](http://www.ml4aad.org/)

This program is free software: you can redistribute it and/or modify it under the terms of the 3-clause BSD license (please see the `LICENSE` file).

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

You should have received a copy of the 3-clause BSD license along with this program (see `LICENSE` file). If not, see [https://opensource.org/licenses/BSD-3-Clause](https://opensource.org/licenses/BSD-3-Clause).
