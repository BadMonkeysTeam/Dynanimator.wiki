**PLEASE NOTE THAT THIS GUIDE IS CURRENTLY NOT UP-TO-DATE.**

**IT SHALL BE REVISED SHORTLY.**

- [Overview](#overview)
- [Node categorization](#node-categorization)
- [Dynanimate nodes](#dynanimate-nodes)
- [DynanimatorFunction nodes](#dynanimatorfunction-nodes)
- [DynanimatorNestedFunction nodes](#dynanimatornestedfunction-nodes)

##Overview
Making a Dynanimator node isn't rocket science. Any self-respecting Dynamo user can do it. Here's how:

Basically all Dynanimator nodes have the same structure, so you can use any of them as a template to make your own Dynanimator nodes. The Dynanimator package contains three kinds of nodes which you can identify by their names:
- [Dynanimate nodes](#dynanimate-nodes): These are the top level nodes that you want to use in your workflow.
- [DynanimatorFunction nodes](#dynanimatorfunction-nodes): These are nested in the [```Dynanimate ....``` nodes](#dynanimate-nodes)
- [DynanimatorNestedFunction nodes](#dynanimatornestedfunction-nodes): These are nested in some of the [```DynanimatorFunction ....``` nodes](#dynanimatorfunction-nodes)

##Node categorization
Dynanimator nodes currently use the following categories:
- ```Dynanimator.Cameras```: For [```Dynanimate ....``` nodes](#dynanimate-nodes) that perform camera animations
- ```Dynanimator.CombinedActions```: For [```Dynanimate ....``` nodes](#dynanimate-nodes) that perform multiple actions
- ```Dynanimator.ElementProperties```: For [```Dynanimate ....``` nodes](#dynanimate-nodes) that alter element properties
- ```Dynanimator.Functions```: For [```DynanimatorFunction ....``` nodes](#dynanimatorfunction-nodes) and [```DynanimatorNestedFunction ....``` nodes](#dynanimatornestedfunction-nodes)

##Dynanimate nodes
A ```Dynanimate ....``` node typically looks like this:
![A look inside a Dynanimate node](https://raw.githubusercontent.com/BadMonkeysInc/Dynanimator/master/wiki_imgs/DynanimateNodeExample.PNG)

It creates a number sequence which is then run through a [```DynanimatorFunction ....``` node](#dynanimatorfunction-nodes) using a ```List.Map``` node. It always contains the following elements:
- A ```List.Map``` node
- A ```Code Block``` node with the formula ```0..(n-1)``` that feeds the ```list``` input of the ```List.Map``` node
- A [```DynanimatorFunction ....``` nodes](#dynanimatorfunction-nodes) that feeds the ```f(x)``` input of the ```List.Map``` node
    - The ```Iteration``` input is left **unconnected**
- Several ```Input``` nodes, in the following order (it just makes sense to always have the same input order):
    - ```Iterations```
    - ```Directory Path```
    - ```View``` (if applicable)
    - All other necessary inputs
- An ```Output``` node attached to the output port of the ```List.Map``` node
    - Its label should be left **blank**

##DynanimatorFunction nodes
A ```DynanimatorFunction ....``` node typically looks like this:
![A look inside a DynanimatorFunction node](https://raw.githubusercontent.com/BadMonkeysInc/Dynanimator/master/wiki_imgs/DynanimatorFunctionNodeExample.PNG)

Using ```Function.Compose```, it creates a function that consists of two sequential operations:  
- An operation that **alters** the Revit model
- An operation that **exports** the model state (typically as an image)

It always contains the following elements:
- A ```Function.Compose``` node
- ```Transaction.End``` nodes at the end of each operation that feeds into the ```Function.Compose``` node
- Two sequential operations as described above
    - The operation that alters the model will typically contain a ```Code Block``` node that computes the parameter for the current iteration which is then used to drive a node that alters the model state. If several operations are to be performed, they will need to be encapsulated in a [DynanimatorNestedFunction node](#dynanimatornestedfunction-nodes).
    - The operation that records the model state will typically contain a node that assembles a file name and a node that exports the model state to that file name.
- Several ```Input``` nodes, in the following order (it just makes sense to always have the same input order):
    - ```Iteration```
        - This input needs to be connected to **both** of the above operations
    - ```Total Iterations```
    - ```Directory Path```
    - ```View``` (if applicable)
    - All other necessary inputs

##DynanimatorNestedFunction nodes
A ```DynanimatorNestedFunction ....``` node typically looks like this:
![A look inside a DynanimatorNestedFunction node](https://raw.githubusercontent.com/BadMonkeysInc/Dynanimator/master/wiki_imgs/DynanimatorNestedFunctionNodeExample.PNG)

This type of node is **only** required if a workflow needs to consist of several operations that alter the model state. Using a ```List.Create``` node, it creates a list of model-altering operations. It always contains the following elements:
- A ```List.Create``` node
- Several operations that alter the model state, feeding their results into the ```List.Create``` node
- Several ```Input``` nodes, in the following order (it just makes sense to always have the same input order):
    - ```Iteration```
        - This input needs to be connected to **all** of the above operations
    - ```Total Iterations```
        - This input needs to be connected to **all** of the above operations
    - All other necessary inputs
- An ```Output``` node attached to the output port of the ```List.Create``` node
    - Its label should always read ```func```