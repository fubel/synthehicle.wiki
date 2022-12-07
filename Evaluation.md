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

## Evaluation Server

To evaluate on the test split, you have to request an API key. The API key is completely free and allows you to send your predictions to our evaluation server. This ensures that we can keep the test split ground truth secret. To obtain an API key and further instructions, please contact us via email (fabian.herzog@tum.de).

Convert your test predictions to json (see Local Evaluation):

```bash
python -m tools.mot_to_json -d {SYNTHEHICLE_DATA} -o prediction.json -p prediction.txt
```

Compress your predictions using zip:

```bash
zip prediction.zip prediction.json
```

Then, evaluate your predictions against the test ground truth using

```bash
python -m tools.evaluation_api -s {API_SERVER} -a {AUTH_TOKEN} -p prediction.zip
```

If the server is online the API will return an experiment token, which can be used to obtain the results once they are ready:

```bash
python -m tools.evaluation_api -s {API_SERVER} -t {EXP_TOKEN}
```

Optionally, you can add `-o results.json` to store the results. If something goes wrong (error in zip, json, or similar), the script should also return the error message. Note that result computation takes 5-10 minutes on average.

To obtain an auth key and the server url, please contact us.

## Evaluation Protocol

For evaluating synthehicle, the predictions are compared against the ground truth annotations using `py-motmetrics`. We follow the usual practice (cf., DukeMTMC, AICityChallenge) and concatenate single-camera predictions and ground truths while keeping the frame numbers unique (i.e., the first frame number of camera 2 will be the maximum frame number of camera 1 plus 1). Currently, we focus on vehicle tracking only - please remove all other classes from your predictions before evaluation.

## Entering the Leaderboard

To enter the leaderboard, your submission needs to be verified. To verify your submission, please provide the following information (the examples given in brackets are to be adjusted):

```
Experiment Token: [9afe788f-3040-4a70-9008-38ed4cbdd92d]
Team / Institution: [MMK, TU Munich]
Algorithm Name: [My Awesome Tracker]
```

either by opening an issue, or writing an email.

# Other Tasks

We will soon offer public evaluation for vehicle re-identification on Synthehicle and some other tasks.