- [Overview](#overview)
- [Node categorization](#node-categorization)
- [Node naming](#node-naming)
- [Dynanimate nodes](#dynanimate-nodes)
- [DynanimatorFunction nodes](#dynanimatorfunction-nodes)
- [DynanimatorFunctionHelper nodes](#dynanimatorfunctionhelper-nodes)
    - [For model alteration](#dynanimatorfunctionhelper-nodes-for-model-alteration)
    - [For combined actions](#dynanimatorfunctionhelper-nodes-for-combined-actions)
    - [For model state export](#dynanimatorfunctionhelper-nodes-for-model-state-export)

##Overview
Making a Dynanimator node isn't rocket science. Any self-respecting Dynamo user can do it. Here's how:

Basically all Dynanimator nodes have the same structure, so you can use any of them as a template to make your own Dynanimator nodes. The Dynanimator package contains three kinds of nodes which you can identify by their names:
- [```Dynanimate```](#dynanimate-nodes) nodes: These are the top level nodes that you want to use in your workflow.
- [```DynanimatorFunction```](#dynanimatorfunction-nodes) nodes: These are nested in the [```Dynanimate```](#dynanimate-nodes) nodes. They combine one or several model altering operations with an export operation.
- [```DynanimatorFunctionHelper```](#dynanimatorfunctionhelper-nodes) nodes: These are nested in the [```DynanimatorFunction```](#dynanimatorfunction-nodes) nodes. They perform an operation on an iteration step.

##Node categorization
Dynanimator nodes currently use the following categories:
- ```Dynanimator._Functions_```: All [```DynanimatorFunction```](#dynanimatorfunction-nodes) nodes should be grouped in this category.
- ```Dynanimator._Helpers_```: All [```DynanimatorFunctionHelper```](#dynanimatorfunctionhelper-nodes) nodes should be grouped in this category.
- ```Dynanimator.ImageExport```: All [```Dynanimate```](#dynanimate-nodes) nodes that export an image should be grouped in this category.

In the future, as other export formats will be made available, they will receive their separate categories.

##Node naming
Node naming follows some basic rules:
- Depending on what a node does, its name always starts with [```Dynanimate```](#dynanimate-nodes), [```DynanimatorFunction```](#dynanimatorfunction-nodes) or [```DynanimatorFunctionHelper```](#dynanimatorfunctionhelper-nodes).
- The second part of the name describes what is being animated, e.g. ```Element Transparency```.
- [```Dynanimate```](#dynanimate-nodes) node names also contain a third part that specifies the output format in parentheses, e.g. ```(As Image)```.
- [```DynanimatorFunctionHelper```](#dynanimatorfunctionhelper-nodes) nodes that perform an export operation shall be named  ```DynanimatorFunctionHelper ExportAsDATATYPE``` (where ```DATATYPE``` is, of course, to be replaced by the actual data type, e.g. ```ExportAsImage```.

##Dynanimate nodes
A ```Dynanimate``` node typically looks like this:
![A look inside a Dynanimate node](https://raw.githubusercontent.com/BadMonkeysInc/Dynanimator/master/wiki_imgs/DynanimateNodeExample.PNG)

It creates a number sequence which is then run through a [```DynanimatorFunction```](#dynanimatorfunction-nodes) node using a ```List.Map``` node. It typically contains the following elements:
- A ```List.Map``` node
- A ```Code Block``` node with the formula ```0..(n-1)``` that feeds the ```list``` input of the ```List.Map``` node
- A [```DynanimatorFunction```](#dynanimatorfunction-nodes) node that feeds the ```f(x)``` input of the ```List.Map``` node
    - The ```Iteration``` input is left **unconnected**
- Several ```Input``` nodes, in the following order (it just makes sense to always have the same input order):
    - ```Iterations``` (if applicable)
    - ```Directory Path```
    - ```View``` (if applicable)
    - All other necessary inputs
- An ```Output``` node attached to the output port of the ```List.Map``` node
    - Its label should be left **blank**

##DynanimatorFunction nodes
A ```DynanimatorFunction``` node typically looks like this:
![A look inside a DynanimatorFunction node](https://raw.githubusercontent.com/BadMonkeysInc/Dynanimator/master/wiki_imgs/DynanimatorFunctionNodeExample.PNG)

Using ```Function.Compose```, it creates a function that consists of two sequential operations:  
- An operation that **alters** the Revit model
- An operation that **exports** the model state

It typically contains the following elements:
- A ```Function.Compose``` node
- ```Transaction.End``` nodes at the end of each operation that feeds into the ```Function.Compose``` node
- Two sequential operations as described above. These will typically be two [```DynanimatorFunctionHelper```](#dynanimatorfunctionhelper-nodes) nodes. In some cases the first operation may not be encapsulated in a [```DynanimatorFunctionHelper```](#dynanimatorfunctionhelper-nodes) node, e.g. ```DynanimatorFunction Phases```.
- Several ```Input``` nodes, in the following order (it just makes sense to always have the same input order):
    - ```Iteration``` (if applicable)
        - This input needs to be connected to **both** of the above operations
    - ```Total Iterations``` (if applicable)
    - ```Directory Path```
    - ```View``` (if applicable)
    - All other necessary inputs

##DynanimatorFunctionHelper nodes
These nodes can have several tasks:
- [Model alteration](#dynanimatorfunctionhelper-nodes-for-model-alteration)
- [Combined actions](#dynanimatorfunctionhelper-nodes-for-combined-actions)
- [Model state export](#dynanimatorfunctionhelper-nodes-for-model-state-export)

What they all have in common is that they perform an action on a given iteration step. The specific properties of the different node types are discussed below. Regardless of the particular node task, most of them typically contain the following elements:
- Several ```Input``` nodes, in the following order (it just makes sense to always have the same input order):
    - ```Iteration``` (if applicable - not present in [export nodes](#dynanimatorfunctionhelper-nodes-for-model-state-export))
    - ```Total Iterations``` (if applicable - not present in [export nodes](#dynanimatorfunctionhelper-nodes-for-model-state-export))
    - All other necessary inputs
- An ```Output``` node attached to the last node of the graph

###DynanimatorFunctionHelper nodes for model alteration
A ```DynanimatorFunctionHelper``` node for **model alteration** typically looks like this:
![A look inside a DynanimatorFunctionHelper node for model alteration](https://raw.githubusercontent.com/BadMonkeysInc/Dynanimator/master/wiki_imgs/DynanimatorFunctionHelperAlterationNodeExample.PNG)
It typically contains the following elements:
- A ```Code Block``` node with a formula that remaps the current iteration to the format required for the operation.
- A node or sequence of nodes that performs a model altering operation based on the given inputs.

###DynanimatorFunctionHelper nodes for combined actions
A ```DynanimatorFunctionHelper``` node for **combined actions** typically looks like this:
![A look inside a DynanimatorFunctionHelper node for combined actions](https://raw.githubusercontent.com/BadMonkeysInc/Dynanimator/master/wiki_imgs/DynanimatorFunctionHelperCombinedNodeExample.PNG)
This type of node is **only** required if a workflow needs to consist of **multiple** operations that alter the model state. Using a ```List.Create``` node, it can combine a number of model-altering operations. It typically contains the following elements:
- A ```List.Create``` node
- Several operations that alter the model state, feeding their results into the ```List.Create``` node. These are typically other [```DynanimatorFunction```](#dynanimatorfunction-nodes) nodes.
- Note that the ```Iteration``` and ```Total Iterations``` inputs need to be connected to **all** of the above operations

###DynanimatorFunctionHelper nodes for model state export
A ```DynanimatorFunctionHelper``` node for **model state export** typically looks like this:
![A look inside a DynanimatorFunctionHelper node for model state export](https://raw.githubusercontent.com/BadMonkeysInc/Dynanimator/master/wiki_imgs/DynanimatorFunctionHelperExportNodeExample.PNG)
It typically contains the following elements:
- A node that exports the model state.
- A ```String.Concat``` node that assembles the file path for the export function. The filename typically consists of the follwoing elements:
    - ```Directory Path``` input
    - Directory delimiter ```\```
    - The name of the view by feeding the ```View``` input into an ```Element.Name``` node
    - Another delimiter: ```_```
    - A number (or in some cases a string) to identify the specific output file fed by the ```NameSuffix``` input, typically converted to a string using a ```String from Object``` node. This input is optional.
    - The file extension