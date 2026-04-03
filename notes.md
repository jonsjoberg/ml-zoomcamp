
## MLOPS maturity

0. No MLOPS
- All code in unorganized notebooks
- Ok for POC that model works

1. DEVOPs, no MLOPS
- Releases are automated
- Unit & Integration tests
- CI/CD
- Ops metrics

- No experimation tracking
- No reproducibility

- Ok, for taking a POC into Production

2. Automated Training
- Training Pipeline
- Experimation tracking
- Model Registry
- Low friction deployment

- Suitable for when you hav 2+ models in productoin

3. Automated Deployment
- Easy to deploy model
- MLPlatform with A/B capabilities
- Model monitoring
- 2+ mature model that is iterated on

4. Full MLOPS automation
- Automated traning
- Automated deployment
- Monitoring drift triggers automatically triggers new training
- Which can be deployed as A/B test to see if drift has been solver
- Must have lot of trust in whole pipeline

### Comments
- Not everything needs to be at level 4 (or even 3)
- 2 with monitoring can be good for a while
- Be pragmatic


## Experiments tracking
- ML Experiments, the process of building an ML model
- Experiment run: each trial of the experiment
- Run artifact: Any file that is associated with a run
- Experiment metadata: All the information relevant to an experiment

### Experiment tracking includes
- Source code
- Environment
- Data
- Model
- Hyperparameters
- Metrics
- ...

### Why
- Reproducibility
- Organization/Standards
- Optimization

### MLFlow
- Tracking
- Models
- Models registry
- Projects


### Tracking experiments with MLFlow
Organizes into runs, that tracks
- Parameters
- Metrics
- Metadata
- Artifacts
- Models

Also logs:
- Source code
- Version of the code (git commit)
- Start and end time
- Author