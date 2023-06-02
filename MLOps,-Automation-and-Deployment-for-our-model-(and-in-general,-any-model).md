## Model Deployment

The general architecture of any system, in particular, ML systems is highly dependent on the specifics of the situation. How many people will be using it? what are the latency requirements for the serving platform? can the model features be precomputed? or we need to compute them in-situ? How often is the base training distribution changing? Each of these questions can change the resulting deployment architecture. Depending on how we answer these questions we might consider building a cache with Redis or saving the features in a vector database or maybe using a feature store like the one in SageMaker, or using a serverless architecture or maybe a monolith, etc. etc. Since we don’t have all the requirement for our case, let’s just consider some sort of base case, with a containerized model deployment and a memory-based db as a feature store, where we assume that the features for each passenger can be, for the most part, precomputed (yes, is an overkill for this case and would be faster to just re-compute features, but let’s do it just for the sake ofexercise).

We could have the following architecture:

![simple ml deplyment drawio](https://github.com/diegommezp28/yet-another-titanic-project/assets/47110686/bf2ae1ce-c7f1-4515-8fa8-20655197a52f)

A serverless function in charge of computing the features. It will first look in the Redis cache to see if we have the said feature already stored, if it does not find it it will compute it and pass the features to the model.
The model serving can be a simple containerized docker app for the restful par of the code, that will receive the feature from the lambda function and send back a response. The containerized deployment allows for quick scalability of the model (assuming that part is the bottleneck of the pipeline).
We could build such simple architecture in basically any major cloud computing service. In this case, we could choose AWS since is the industry standard and have integrations with basically any other MLOps service we can think of. For example, we could design our container for it to be deployed with SageMaker which in turns could facilitate the monitoring of our deployed model.

## Model Training / Experiment Tracking
For this part of the life cycle, we could use a tool like MLFlow. It already has integrations with all major ML cloud frameworks like SageMaker, so we could automatically deploy the models after training and evaluation. Also, we can use its experiment tracking tools to help with te actual model construction.

## Model Registry
We can track, version and manage our ML training pipeline using, for example, MLFlow model registry to keep track of the lifecycle of our model.

## Monitoring / Distribution-shift detection
For this part we could use something like AWS CloudWatch together with SageMaker to continuously evaluate our production models and send some sort of notification if a sudden performance drop is detected. 

