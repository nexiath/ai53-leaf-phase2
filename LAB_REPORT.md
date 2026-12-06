# AI53 Phase 2 lab report

At each milestone, copy the observed results under **Checkpoint**, then answer the matching **Question** from the Lab Guide.

## Milestone 1 · Inspect the model handoff

### Checkpoint 1 · Evidence

- GitHub repository URL: https://github.com/nexiath/ai53-leaf-phase2
- Expected model version: `phase1-reference-v1`
- Three class labels: `angular_leaf_spot`, `bean_rust`, `healthy`
- First pushed commit SHA: `a3f6fa2dd9cf2bc3b3d434f4cbefe06c2b750aee`

### Question 1 · Explanation

Answer: The model version (`phase1-reference-v1`) identifies the trained artifact itself: the exact weights and label order produced in Phase 1 and stored in the ONNX metadata. It tells us *which model* makes the predictions. The Git SHA identifies one exact snapshot of the whole project (code, Dockerfile, dependencies lock file, model file and data samples) at the moment of the commit. It tells us *which code and files* were used. Together they make a release traceable: the SHA says what was deployed, the model version says which model that deployment serves. The two can change independently (new code with the same model, or a new model with the same code).

## Milestone 2 · Serve predictions with FastAPI

### Checkpoint 2 · Evidence

- Final API test count after TODO 1: 7 passed
- Browser prediction JSON for `data/current/leaf-01.jpg` (`UNAVAILABLE` and the error shown if the page gives no prediction):

```json
{"label":"angular_leaf_spot","confidence":0.5016347169876099,"model_version":"phase1-reference-v1"}
```

### Question 2 · Explanation

Answer: `/health` only checks that the process is running and the web server answers (liveness); it returns `ok` even if the model failed to load. `/ready` checks that the model was actually loaded at startup (`app.state.model` is not `None`) and returns its version; otherwise it answers 503. So `/ready` tells whether the service can really serve predictions, which is why Render uses it as the health check before routing traffic. The model version is part of each prediction so every answer is traceable to the model that produced it: when several versions coexist (staging vs production, rollback, A/B test), we can tell which model gave which result, debug a wrong prediction and compare the quality of versions.

## Milestone 3 · Run tests and build in GitHub Actions

### Checkpoint 3 · Evidence

- Local branch: `main`
- Local commit SHA: `fe82f1f6869c3b067523b828681c9e1f701ee11a`
- Local API test count: 7 passed
- Actions run source (`main`, `PULL REQUEST` or `UNAVAILABLE`): `main`
- Actions run URL: https://github.com/nexiath/ai53-leaf-phase2/actions/runs/47685860369
- `tests` job status: `PASS`
- `docker-build` job status: `PASS`
- Container smoke result or first failed CI step: `PASS GET /ready (model_version=phase1-reference-v1)`, `PASS GET /health`, `PASS POST /predict (label=angular_leaf_spot, model_version=phase1-reference-v1)`

For the two job statuses, use `PASS`, `FAIL`, `PENDING`, `SKIPPED`, `CANCELLED` or `UNAVAILABLE`. Use `SKIPPED` when Actions shows that a job was skipped. Use `UNAVAILABLE` for missing CI evidence.

### Question 3 · Explanation

Answer: `needs: tests` makes `docker-build` depend on the `tests` job: the image is only built and smoke-tested if the API tests passed, and the job is skipped otherwise. This enforces an order (test, then package) and avoids producing an image from code that is known to be broken. We check the run on `main` after the merge because the pull request run tested a trial merge of the branch at that moment; the merge commit on `main` is a new snapshot (new SHA) and it is the one that will actually be released. `main` may also have received other commits in the meantime. Checking the run for the exact `main` SHA proves that the commit we deploy in staging passed CI.

## Milestone 4 · Verify a staging release

### Checkpoint 4 · Evidence

- Mode (`RENDER` or `LOCAL`): `LOCAL`
- Target URL: http://127.0.0.1:8000
- Tested commit SHA: `fe82f1f6869c3b067523b828681c9e1f701ee11a`
- Expected model version from Checkpoint 1: `phase1-reference-v1`
- Observed model version from `/ready` (`UNAVAILABLE` if it returned none): `phase1-reference-v1`
- Smoke check result (`PASS` or `FAIL`): `PASS`
- First error, if any: none
- Earlier Render attempt, if switching to local (URL if available and reason for switching): none

### Question 4 · Explanation

Answer: No. `/health` returning 200 only proves the process is alive, not that it serves the right model. An unexpected model version means the release does not match what was tested and approved, so its predictions cannot be trusted or traced; the smoke check would fail and the deployment must be blocked (and rolled back if needed). I would first check which artifact is actually deployed: the commit SHA of the running deploy against Checkpoint 3, then the `/ready` version and the model file packaged in the image (`model/` copied by the Dockerfile, ONNX metadata). This tells whether the wrong commit was deployed, a stale image or cache was reused, or the model file was replaced without updating the expected version.

## Milestone 5 · Compare input distributions

### Checkpoint 5 · Evidence

Fill each row from its own `summary.json`. Use the file from the CURRENT report for the first row and the file from the SHIFTED report for the second. In both files, `current_mean` is the mean brightness of the batch you checked. Use the exact `score` (p-value) and `threshold` (cutoff). Enter `DRIFT` when `drift_detected` is true and `NO DRIFT` when it is false.

| Batch | Reference mean (`reference_mean`) | Batch mean (`current_mean`) | Method | Score | Threshold | Result (`DRIFT` or `NO DRIFT`) |
| --- | --- | --- | --- | --- | --- | --- |
| `CURRENT` | 0.4724440528104574 | 0.47574189751633994 | K-S p_value | 0.8079631540901643 | 0.05 | NO DRIFT |
| `SHIFTED` | 0.4724440528104574 | 0.16466240836601304 | K-S p_value | 1.6911233892144742e-17 | 0.05 | DRIFT |

- Final full test count: 9 passed

### Question 5 · Explanation

Answer: Evidently compares the brightness distributions with a Kolmogorov–Smirnov test; drift is flagged when the p-value is at or below 0.05. For CURRENT, p = 0.808 > 0.05: the new photos look like samples from the same distribution as the reference (means 0.476 vs 0.472), so NO DRIFT. For SHIFTED, p ≈ 1.7e-17 ≤ 0.05: such a difference is practically impossible by chance; the mean brightness dropped from 0.472 to 0.165, so DRIFT. In the field, this shift could come from photos taken at dusk, under cloud cover or in the shade, a new phone or camera with different exposure settings, or a change in how photos are captured or compressed before upload. Drift on the inputs only says the data changed, not that predictions are wrong: the model may still be correct on darker photos, or be wrong even without drift. To measure accuracy we must compare predictions with the true disease of each leaf, so we need labels (ground truth from experts) for a sample of the recent photos.

### Team decision (5.5)

Decision for CURRENT: **MONITOR**. Supporting result: p-value 0.808 > 0.05, NO DRIFT, means almost identical. Next step: keep the model in production and run the same comparison on the next batch.

Decision for SHIFTED: **REPAIR**. Supporting result: p-value 1.7e-17 ≤ 0.05, DRIFT, mean brightness divided by about 3 (0.472 → 0.165). The photos are the same leaves, only darkened, so the cause is the capture conditions, not a change in the diseases. Next step: find and fix the cause (lighting, camera settings, upload pipeline), for example by asking users to retake photos in better light or by adding a brightness check or correction before prediction; then label a sample of the dark photos to measure their accuracy. If the darker conditions are permanent and accuracy drops, plan a RETRAIN with darker labeled images or brightness augmentation.

Extra case (accuracy drops after a repair, another model version exists): first evaluate the other version offline on the same recent labeled images, and compare it with the current version on the same metrics (accuracy and per-class errors). If it is clearly better on this recent data, switching is faster and cheaper than retraining. If neither version is good enough, the data itself has changed and we retrain with the new labeled images. In staging, I would check that `/ready` and `/predict` report the new expected model version, that the deployed commit SHA matches CI, that the smoke test passes, that the label set and preprocessing are unchanged, and that predictions on a labeled sample reach the expected accuracy before approving the release (keeping the old version ready for rollback).
