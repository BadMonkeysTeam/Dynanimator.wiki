Making a Dynanimator node isn't rocket science. Any self-respecting Dynamo user can do it. Here's how:

Basically all Dynanimator nodes have the same structure, so you can use any of them as a template to make your own Dynanimator nodes. The Dynanimator package contains three kinds of nodes which you can identify by their names:
- ```Dynanimate ....```: These are the top level nodes that you want to use in your workflow.
- ```DynanimatorFunction ....```: These are nested in the ```Dynanimate ....``` nodes
-  ```DynanimatorNestedFunction ....```: These are nested in some of the ```DynanimatorFunction ....``` nodes

##Dynanimate nodes
A ```Dynanimate ....``` node typically looks like this:
![A look inside a Dynanimate node](https://raw.githubusercontent.com/BadMonkeysInc/Dynanimator/master/wiki_imgs/DynanimateNodeExample.PNG)
###Necessary nodes
A ```Dynanimate ....``` node always contains the following elements:
- a ```List.Map``` node
- a ```Code Block``` node with the formula ```0..(n-1)``` that feeds the ```list``` input of the ```List.Map``` node
- a ```DynanimatorFunction ....``` custom node that feeds the ```f(x)``` input of the ```List.Map``` node
- several ```Input``` nodes
- an ```Output``` node attached to the output port of the ```List.Map``` node, its **label left blank**
