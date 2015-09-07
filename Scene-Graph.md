## SceneGraph:

This is the basic scene graph structure of MARS. Basically every state has an own rootNode and is attached to the main rootNode of MARS. The SimState consist mainly of 3 subnodes. The terrain node and two collection nodes for AUVs and SimObjects.
The raydetectable node is a special one. It is used to detect finely graduated if an object is detectable by raycasting, see sonar.

![](https://github.com/iti-luebeck/MARS/blob/master/Documentation/SceneGraph/img/SceneGraph.png)