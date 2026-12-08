BRACK-LSTM Anonymous Reproducibility Package
This repository contains the BRACK-LSTM implementation and supporting files for bilateral tie-rod force estimation. This README describes the contents of the package.
Package contents
Path	Contents
src/brack_lstm/	Python package containing the model, state estimation, data handling, training, evaluation, and statistical utilities.
scripts/	Command-line scripts for data preparation, cross-validation, final fitting, external evaluation, baselines, ablations, robustness checks, efficiency profiling, repository verification, and tabular audits.
configs/	Experiment settings (base.yaml) and input-channel mappings (channel_map.yaml).
data/README.md	Documentation for obtaining the public source data, preparing per-run files, and mapping channels to the package schema. The source datasets are not included.
tests/	Tests for partitioning, calibration, and statistical utilities.
reported_results/	CSV tables supplied with the package, together with a README describing those files.
reference_logs/	Logs from repository checks and tabular audits, together with a README explaining their scope. These files are not model-training logs.
requirements.txt, environment.yml, pyproject.toml	Python dependencies, Conda environment specification, and package metadata.
MANIFEST.sha256	File integrity manifest.
LICENSE, .gitignore	License text and Git ignore rules.


Python modules
Module	Contents
model.py, ukf.py, losses.py	BRACK-LSTM model components, unscented Kalman filter, and training loss functions.
data.py, preprocessing.py, splits.py	Dataset loading, preprocessing, and run partitioning.
engine.py, workflow.py, reproducibility.py	Training and evaluation orchestration and reproducibility utilities.
calibration.py, metrics.py, statistics.py	Calibration, evaluation metrics, and statistical calculations.
baselines.py, config.py	Comparison-model utilities and configuration loading.


Command-line scripts
Script	Purpose
prepare_public_data.py	Convert downloaded source files to the package's canonical run format.
verify_repository.py	Check repository structure and configuration.
run_cv.py, fit_final.py	Run the cross-validation workflow and fit the final model.
evaluate_external.py	Run the external evaluation workflow.
run_baselines.py, run_ablations.py	Run comparison models and component ablations.
run_robustness.py, run_efficiency.py	Run robustness checks and efficiency profiling.
audit_reported_results.py	Audit the supplied tabular files.


The package includes source code, configuration, documentation, tests, supplied CSV tables, and repository-check logs. It does not include the source datasets or trained model checkpoints.
