Making a Dynanimator node isn't rocket science. Any self-respecting Dynamo user can do it. Here's how:

Basically all Dynanimator nodes have the same structure, so you can use any of them as a template to make your own Dynanimator nodes. The Dynanimator package contains three kinds of nodes which you can idetify by their names:
- ```Dynanimate ....```: These are the top level nodes that you want to use in your workflow.
- ```DynanimatorFunction ....```: These are nested in the ```Dynanimate ....``` nodes
-  ```DynanimatorNestedFunction ....```: These are nested in some of the ```DynanimatorFunction ....``` nodes