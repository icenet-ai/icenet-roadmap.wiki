## Overview

This page describes the overall architecture of the IceNet pipeline and details of implementation(s) / repositories that support its deployment and execution.

## Technical overview

[The model][1] is effectively an exemplar of operationalising a characteristic DL model, the underpinning pipeline approach should be fittable to any similar model.

As such, the execution environment needs to remain as portable and supportable as possible. This is not a technical adoption exercise but rather a best-practice implementation adopting SRE/DevOps style release and support considerations to produce a high uptime, reliable and continuously delivered model.

### Decomposing [IceNet2][1]

**Currently the IceNet2 code is private, please ask Tom Andersson for access if required.**

The original [IceNet procedure][2] worked on the following high level principle:

1. Source data, project and preprocess the variety of [SIC][3]/[reanalysis][4]/[simulation][5]/[forecast][6] data, involving some cross dataset processing
1. Create necessary data store for full dataset
1. Pre-train with simluation data (CMIP6 MRI-ESM2.0/EC-Earth3 ensembles 1850-2100)
1. Fine-tune train/calibrate with observational data (SIC/ERA5 reanalysis data 1979-2011)
1. Validate (2012-2017)
1. Test generalisation (2018-2020)

The training took place with an ensemble of variantly initialised models and the [published code will be made available here.][7] This is a very standard ML pipeline to consider.

#### IceNet influence on IceNet2

The process listed above will be largely the same for IceNet2, with some alterations to process, train and predict based purely on daily data. Thankfully, much of the work for this is already done, but we look to refactor the existing research code to facilitate ongoing operational predictions, transferred retraining with up-to-date sources and research activities that can be easily adopted into the pipeline. 

To do this I will use some [common strategies][8] found in [SRE-style roles][9] as the foundation for ongoing continual improvements to the model. Though this thinking is commonly used in commercial and business deployments, these tactics are not in any way pinned to such areas and are definitely required to produce a maintainable, flexible pipeline that can support applications and services into the future. 

#### Resultant design requirements

* The implementation of the execution environment is to be distinct from the model code - infrastructure provisioning code and model code will live in different repositories and be distinctly packaged. This will allow the pipeline to be adapted for use with other models looking forward.
* CI/CD workflows are defined for keeping track of packages deployed and facilitate ease of failover/deployment.
* Monitoring and supportability are critical and will be specified.
* To avoid vendor lock-in we only entertain strict dependencies, to ensure future portability and reproducability.
* The pipeline will facilitate blue-green deployment for staging and consider the practicality of ongoing research usage.
* Each model-run environment needs to be capable of running an ensemble of models, with local post processing prior to egress (if desired).
* The intention is that the processing chain can be easily invoked by support staff and monitored as required. As such, any stage of the workflow should be subject to documented manual intervention.

### Conceptual Design

![Pipeline overview](https://github.com/alan-turing-institute/IceNet-Project/wiki/Pipeline%20Layout.png)

The IceNet2 code requires some level of refactoring from the original research codebase to distinctly separate the tasks out. 



#### Input

#### Output

The aim is to output both a mean and standard deviation for the sea ice concentration at each grid cell and lead time. The NetCDF will be CF compliant with the following dimensions: leadtime, y, x, quantities, where the quantities will be a set containing 'mean' and 'std', in the first instance.


### Packaging

### Execution 

### CI/CD Workflows

## Operations and Support

### Source Repositories

[1]: https://github.com/tom-andersson/icenet2
[2]: https://doi.org/10.31223/X5430P
[3]: http://osisaf.met.no/p/ice/
[4]: https://cds.climate.copernicus.eu/
[5]: https://esgf-node.llnl.gov/projects/esgf-llnl/
[6]: https://www.ecmwf.int/en/forecasts/datasets
[7]: https://github.com/tom-andersson/icenet-paper
[8]: https://blog.christianposta.com/deploy/blue-green-deployments-a-b-testing-and-canary-releases/
[9]: https://www.oreilly.com/content/a-brief-guide-to-running-ml-systems-in-production/
