
## Radial and Dendrogram Visualization for Phylogenetic Trees

Each visualization is a module. For the **Radial visualization** see the file [**radial**](https://github.com/AdrVB/Radial-Dendrogram-Visualization/blob/main/App/server/public/visualization/radial.js) and for the **Dendrogram Visualization** see the file [**dendrogram**](https://github.com/AdrVB/Radial-Dendrogram-Visualization/blob/main/App/server/public/visualization/dendrogram.js). Each one of these modules have the same methods to build, draw and manipulate the tree. However, some methods are specific of one of the visualizations.  

This modules draw radial and dendrogram visualizations from a JSON object, containing a phylogenetic tree.

### Features
+ [Tree visualization in Dendrogram and Radial formats](#construct-the-tree)
+ [Add labels to the nodes and links](#tree-labels)
+ [Colapse and expand nodes](#colapse-and-expand)
+ [Change node color and size](#tree-style)
+ [Change link thickness](#change-link-size)
+ [Change labels size](#change-labels-size)
+ [Integration of complementary data (year, location, sex, etc)](#tree-filters)
+ [Rescale the tree](#rescale-tree)
+ [Save the current study (in a JSON file)](#save-study)

## [**Construct the tree**](#construct-the-tree)
To view the radial or dendrogram, first, you need to build the tree, by passing the JSON data. Then you can draw it where you want. Each of these steps is a method as specified below:

### [1. Build the tree](#1-build-the-tree)

```javascript
const graph = build(data)
```

This method receives a JSON object. This objet contains the phylogenetic tree and needs to have at least the field `links`. This field is an array with the tree links. Each link needs to have a `source`, a `target` and a `value` field.

- `source`: the node where the link starts
- `target`: the node where the link ends
- `value`: the link size  

Example of the JSON object:

```json
{
    "links": 
    [
        { "source": "node_A", "target": "node_B", "value": 1.625 }
    ]
}
```
The method returns the tree that was built.

### [2. Draw the tree](#2-draw-the-tree)

```javascript
draw('#container', graph.tree)
```

This method draws the tree that was previous built. Receives the place to draw the tree (container) and the tree (graph.tree).

## [**Tree Labels**](#tree-labels)
The tree can have labels on the nodes and links. The nodes are divided in two types leaf nodes and parent nodes. The labels on the leaf nodes are draw by default. The other labels can be added with the following methods. It is also possible to change the labels size.

### [Add labels to the parent nodes](#add-labels-to-the-parent-nodes)
```javascript
addInternalLabels()
```

### [Add labels to the links](#add-labels-to-the-links)
```javascript
addLinkLabels()
```

### [Change labels size](#change-labels-size)
```javascript
changeLabelsSize(value)
```
The value is the new size for the labels. Where this method is called, all labels (nodes and links) are affected.

## [**Colapse and expand**](#colapse-and-expand)
By default, a listener is added to all nodes, that when they are clicked, that node is collapsed. When a node is colapsed, all of the children of that node are removed. When the node is clicked again, the children are draw at the same positions.

## [**Tree Style**](#tree-style)
It is possible to change the color of the nodes and the thickness of the links.

### [Add style to nodes](#add-style-to-nodes)

```javascript
addNodeStyle()
```
This method adds size and color to the nodes. The default color is black.

### [Add style to links](#add-style-to-links)

```javascript
addLinkStyle()
```
This method adds the thickness to the links.

### [Change node color](#change-node-color)

```javascript
changeNodeColor(node, color)
```
This method changes the color of the node. Receives the node to change and the color.

### [Change node size](#change-node-size)

```javascript
changeNodeSize(value)
```

### [Change link size](#change-link-size)

```javascript
changeLinkSize(value)
```

## [**Tree Filters**](#tree-filters)

```javascript
applyFilter(filter)
```
Applies the filter to the tree. A filter is a object with the following fields:
```JSON
{
    "name": "The filter name",
    "line": "The lines containg the profiles ids",
    "column": "The columns to filter by"
}
```

```javascript
buildBarChart(name, lines, columns, colors)
```
Constructs bar charts in the leaf nodes. The parameters are the filter fields.

## [**Rescale tree**](#rescale-tree)
It is possible to rescale the tree. Exists two scales to view the tree, the linear scale and the logarithmic scale.

```javascript
applyLinearScale()
```
To use the linear scale.

```javascript
applyLogScale()
```
To use the logarithmic scale.

```javascript
horizontalRescale(increment)
```
Rescales the tree horizontally, according to the appllied scale. The parameter increment indicates if the rescale is to increment or to decrement.

## [**Dendrogram only**](#dendrogram-only)

```javascript
alignNodes()
```
Ignores the link size and draws the dendrogram with the nodes aligned by dept.

```javascript
verticalRescale(increment)
```
Rescales the tree vertically, according to the appllied scale. The parameter increment indicates if the rescale is to increment or to decrement.

## [**Radial only**](#radial-only)

```javascript
addSpread()
```
Separates the nodes and links, by appling a spread function to the radial algorithm. Increases the algorithm time to O(v^2), where v is the number of nodes.

## [**Save study**](#save-study)

```javascript
const json = save()
```
Saves the current study in a JSON object.

```javascript
load('#container', json)
```
Loads the saved study from a json object. The json object is the return of the `save` function.

## Other functions
### [Get nodes names](#get-nodes-names)

```javascript
const nodes = getNodes()
```
Returns the nodes names.