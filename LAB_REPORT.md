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

- Local branch:
- Local commit SHA:
- Local API test count:
- Actions run source (`main`, `PULL REQUEST` or `UNAVAILABLE`):
- Actions run URL:
- `tests` job status:
- `docker-build` job status:
- Container smoke result or first failed CI step:

For the two job statuses, use `PASS`, `FAIL`, `PENDING`, `SKIPPED`, `CANCELLED` or `UNAVAILABLE`. Use `SKIPPED` when Actions shows that a job was skipped. Use `UNAVAILABLE` for missing CI evidence.

### Question 3 · Explanation

Answer:

## Milestone 4 · Verify a staging release

### Checkpoint 4 · Evidence

- Mode (`RENDER` or `LOCAL`):
- Target URL:
- Tested commit SHA:
- Expected model version from Checkpoint 1:
- Observed model version from `/ready` (`UNAVAILABLE` if it returned none):
- Smoke check result (`PASS` or `FAIL`):
- First error, if any:
- Earlier Render attempt, if switching to local (URL if available and reason for switching):

### Question 4 · Explanation

Answer:

## Milestone 5 · Compare input distributions

### Checkpoint 5 · Evidence

Fill each row from its own `summary.json`. Use the file from the CURRENT report for the first row and the file from the SHIFTED report for the second. In both files, `current_mean` is the mean brightness of the batch you checked. Use the exact `score` (p-value) and `threshold` (cutoff). Enter `DRIFT` when `drift_detected` is true and `NO DRIFT` when it is false.

| Batch | Reference mean (`reference_mean`) | Batch mean (`current_mean`) | Method | Score | Threshold | Result (`DRIFT` or `NO DRIFT`) |
| --- | --- | --- | --- | --- | --- | --- |
| `CURRENT` | | | | | | |
| `SHIFTED` | | | | | | |

- Final full test count:

### Question 5 · Explanation

Answer:
