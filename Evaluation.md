# Local Evaluation

# Evaluation Server

To evaluate on the test split, you have to request an API key. The API key is completely free and allows you to send your predictions to our evaluation server. This ensures that we can keep the test split ground truth secret. To obtain an API key and further instructions, please contact us via email (fabian.herzog@tum.de). If you are not familiar with APIs you can open a GitHub issue and attach your predictions - we will evaluate them for you

# Evaluation Protocol

For evaluating synthehicle, the predictions are compared against the ground truth annotations using `py-motmetrics`. We follow the usual practice (cf., DukeMTMC, AICityChallenge) and concatenate single-camera predictions and ground truths while keeping the frame numbers unique (i.e., the first frame number of camera 2 will be the maximum frame number of camera 1 plus 1).