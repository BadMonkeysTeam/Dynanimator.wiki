Before publishing a new version of the package make sure to check all items on the following list:
- **Replace package contents**: Replace everything in the local package subfolders ```dyf``` and ```extra``` with the contents of the respective subfolders of folder ```package``` on the repository.
- **Check node categories**: Make sure that all nodes are categorized properly according to the [node categorization guide](How-To-Make-a-New-Dynanimator-Node#node-categorization)
- **Check node input and output labels**: For new nodes, make sure that the input and output labels are correctly named and sorted in the correct order as detailed in the [guide](How-To-Make-a-New-Dynanimator-Node). 
    - Changing the input order of an already published node will break existing workflows.
- **Check package dependencies**: Make sure to have the most current versions of all dependencies installed. 
    - For more background on the reasons for this, see [this Dynamo issue](https://github.com/DynamoDS/Dynamo/issues/3433).
    - Dynanimator currently has the following dependencies:
      - ```Clockwork for Dynamo 0.7.x```
    - This also means that a new Dynanimator version should be published **every time** one of its dependencies is updated on the package manager.