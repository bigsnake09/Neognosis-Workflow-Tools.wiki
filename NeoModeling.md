The NeoModeling Blender addon provides additional modelling utilities

# Vertex To Mask
Ui Path: `Edit Mode (Vertex) -> Vertex -> (Neognosis) Helpers -> Vertex To Mask`

Generates a sculpt mask from the current vertex selection. This is useful for sculpting a terrain mesh without pulling the vertices that connect to a track wall around too.

# Rip Edges To NURBS Curve
UI Path: `Edit Mode (Edge) -> Edge -> (Neognosis) Helpers -> Rip Edges To NURBS Curve`

Separates the selected edges from the mesh and converts it into a curve with the NURBS spline type. Optional settings can be configured in the operator window.

Once ripped the tool will pull you out into Object mode and leaves only the new curve selected. This is so you can quickly select and perform a Setup Curve Array.

### Tilt
How much the spline points will be tilted. This defaults to 90 so Z is up.

### Use Z Up
Whether the spline will use the Z Up twist method or not

### Close
Whether the spline will be closed (enables Cyclic U)

# Setup Curve Array
UI Path: `Object Mode (Object) -> (Neognosis) Helpers -> Setup Curve Array`

Takes the first selected mesh and attaches an array and curve modifier to it, referencing the first selected curve.

The array modifier uses the fit to curve mode by default and the curve modifier uses the Y axis.

One done the curves pivot will also be moved to the meshes, removing finicky work needed to properly align the pivots for the deformation.

# Setup Normal Auto Smooth
UI Path: `Object Mode (Object) -> (Neognosis) Helpers -> Setup Normal Auto Smooth`

Applies smooth shading to the selected objects and then enables auto-smooth and sets the angle threshold to 180.

Basically just a little helper to quickly configure objects for setting hard edges.

