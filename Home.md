Wiki under development.

The main HiCoNet package is led by Shuzhao Li. 

A server that takes web based input (two or more data matrices, minimal user fields), gives the queue to workers, and display result after a worker finishes (JSON returned). A Docker container will be built.

## Planning
Setting up a web server (JR)

Javascript based visualization of data.
Current version has HiCoNet.export_json working, simple cytoscape.js working.

Building Docker container (Steve).

Application to ImmPort datasets.

Add time_difference feature (SL)

## Note
To change number of permutation for now -
in hiconet.input_functions:
NUM_PERMUTATION = 200