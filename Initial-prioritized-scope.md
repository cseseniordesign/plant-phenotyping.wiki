# Product Backlog: 
## Release 1
Set up Github accounts, set up HCC accounts, maintain the ZenHub board, create the backlog (user stories), set up the environment on the HCC server, transfer the data sets to HCC, understand, run, and profile the code.
## Release 2
Create a workflow and a user guide for the project, so users can use the workflow to create the output for all plants.
## Release 3
Using image processing to get the height and weight of inflorescence, plant height, and stem height. Draw the growth graph.
## Release 4
Create a workflow that converts the 3-Dimensional data into 2-dimensional. Addressable by date and line (each day + line = 1 zip file).  
Create a library that can access any file within the zip file.
Input to the library will be Date, Line, Images requested, the output will be numpy array or png.
## Release 5
1. Improve input robustness of the GreenhouseEI library. 
2. Update the workflow. Predict Workflow now makes use of the library to extract numpy arrays from the compressed dataset. Predict Workflow now clusters the zip2np and predict jobs into groups of 50. Zip Workflow now clusters zip jobs into a group of 50.
3. Update the library so that it can work with two kinds of datasets.
4. Continuous integration and unit test on Travis CI.
## Release 6
1. Integrate the project into Schnable Lab’s repository.
2. Design a poster for the showcase.
3. Write an abstract about optimize plant phenotyping based on the Pegasus workflow.
# Business Requirement: 
N/A


