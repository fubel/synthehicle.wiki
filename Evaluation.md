# Multi-Vehicle Multi-Camera Tracking

## Local Evaluation

You can locally evaluate on the train split (or any subset of the train split). Please store your multi-camera tracking predictions in MOTChallenge format for each camera separately. Then, use the `mot_to_json` script to combine the results. For example, to prepare evaluation on the entire train split with predictions saved as "prediction.txt" in each of the camera directories, call

```bash
python -m tools.mot_to_json -d {SYNTHEHICLE_DATA} -c splits/train.txt -o prediction.json -p prediction.txt
```

to produce an evaluation-ready output `prediction.json`. Use the same script to generate the ground truth json by calling 

```bash
python -m tools.mot_to_json -d {SYNTHEHICLE_DATA} -c splits/train.txt -o ground_truth.json
```

Use the `evaluate_json` script to compare your predictions against ground truth:

```bash
python -m tools.evaluate_json -p prediction.json -g ground_truth.json
```

Hint: Calling `evaluate_json` with `ground_truth.json` as both prediction (`-p`) and ground truth (`-g`) parameter should yield an IDF1 of `1.0`.

## Evaluation Protocol

For evaluating synthehicle, the predictions are compared against the ground truth annotations using `py-motmetrics`. We follow the usual practice (cf., DukeMTMC, AICityChallenge) and concatenate single-camera predictions and ground truths while keeping the frame numbers unique (i.e., the first frame number of camera 2 will be the maximum frame number of camera 1 plus 1). Currently, we focus on vehicle tracking only - please remove all other classes from your predictions before evaluation.
