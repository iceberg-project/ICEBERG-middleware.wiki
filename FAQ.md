# Frequently Asked Questions

## Q1. What is ICEBERG-middleware?
Middleware enables communication and data management for distributed applications.  For ICEBERG this is a layer between user inputs via command line (or, in the future, possibly Jupyter notebooks) and high performance computing (HPC) systems.  The user provides a dataset (images) and processing parameters such as model name, requested resources, and use case.  The middleware has been created to use pipelines, stages, and tasks to optimize and parallelize the image processing code for execution on HPC systems. 
## Q2. Who may want to use ICEBERG?
Anyone wishing to process large volumes of high resolution satellite imagery will be interested.
The first version of ICEBERG is geared toward students and scientists in geology, biology, and ecology fields and specifically using WorldView imagery.  However, the system is flexible enough to handle deployment of codes in many other disciplines and data from other satellites. 
## Q3. What are the ICEBERG pilot use cases?
The ICEBERG project started with 4 pilot use cases: Seals detection, penguin colony detection, Arctic stream delineation, and pan-Antarctic landcover.  As of 9/06/19, the seals processing code and middleware is publicly available while the other use cases are in various stages of development.  See the individual repositories of iceberg-project or contact iceberg-ci@googlegroups.com for the current status.
## Q4. What are the system requirements to use ICEBERG?
ICEBERG is written in Python and can run from most any desktop or laptop device.  Dependencies are installed automatically via pip.  Access to HPC resources is recommended for full functionality be it a campus cluster or national supercompter.  We use PSC's XSEDE machine 'bridges' (see https://portal.xsede.org/allocations/startup for information on Startup allocations.)  GPUs may be required depending on the processing code.
## Q5. How do I use ICEBERG?
First, some assembly is required.  You will install the middleware on a VM (virtual machine) locally (or perhaps on something like XSEDE's JetStream) and install the processing code on the HPC.
See:
* [[README|https://github.com/iceberg-project/ICEBERG-middleware/blob/devel/README.md]]
## Q6. How does ICEBERG NOT do?
ICEBERG is not intended to develop code or train CNN models.  We also do not supply compute resources, such as XSEDE.  The individual PIs of ICEBERG may be kind enough to offer consultation on code development, training, using your own local compute resources of preparing a proposal for a national compute allocation.