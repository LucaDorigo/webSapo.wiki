The webSapo interface consists in a [header](###header) and a set of blocks for modeling the investigated system and setting the analysis parameters:

- the **Variable & Dynamics Laws** block declares the system variables and their dynamics
- the **Parameters & Constants** block specifies system parameters and constants and constrains their values
- the **Directions & Initial Set** block defines both directions and templates for parallelotope bundles. Moreover, it also declares the initial value set
- the **Reachability** block sets the number of epochs to be produced during the analysis and the maximum length of the parallelotope edges involved in bundles
- the **Synthesis** block, which exclusively appears when the user aims to perform a synthesis analysis,  defines an STL specification for the system and the maximum number of parameter splits admitted during the synthesis

![The just opened webSapo UI](images/reachability_empty.png)



### Header

The left side of the header contains a selector for the kind of analysis the user may want to perform: it can be set to either _reachability_ or _synthesis_. 

In the centre, there is an action button whose effect depends on the webSapo status: when no analysis result is available, this button starts the analysis itself; when, instead, the analysis has been already performed, the button changes colour and plots the reach set and the parameter set (see [here](###plots)).

Finally, a file menu is located on the right side of the header. The user can reset, load, and save the project from this menu, i.e., the defined system and analysis parameters. Moreover, the corresponding Sapo SIL file can be exported and, symmetrically, the results produced by a Sapo standalone analysis can be loaded to be plotted. The menu also gives the chance to load some examples in the interface.

<img src="images/menu.png" alt="The file menu" style="zoom:33%;" />

### Variable & Dynamics Laws

This block declares the system variables and their dynamics. Initially, it exclusively contains a button "_New Variable_" that makes appear a row associated with a new variable. When the row has been filled by providing the variable name and its dynamics, a new variable can be added again. The users can delete one of the variables by clicking on the cross in the corresponding row.

<img src="images/adding_a_variable.png" alt="Adding a variable" style="zoom:40%;" />



### Parameters & Constants

System parameters and constants can be defined in this block by clicking on the button "_New Parameter_". This action adds a row in which the name and the value range of the new parameter can be specified. The parameters domain ranges in a proper interval, while the constant values range is a singleton. As for the variables, a parameter/constant can be deleted by clicking on the cross nearby its name.

<img src="images/adding_a_parameter.png" alt="Adding a parameter" style="zoom:40%;" />

### Directions & Initial Set

This block contains two buttons: "_Directions and Initial set_" and "_Templates_". The former button defines the bundle directions and the initial set, while the latter button assigning specific directions to the bundle parallelotopes. 

#### The "_Directions and Initial set_" button

The button "*Directions and Initial set*" opens a new window that, initially, exclusively contains the "*New direction*" button. A new direction is added and the corresponding row appears by clicking on it. From left to right, each direction row contains:

- a cross which, whenever clicked, deletes the direction
- the direction identifier that is a natural number associated with each direction
- a text field that is devoted to the direction specification and, by definition, must be filled by an expression linear in the system variables
- a relation selector which can be set to either ">=", "<=", "=", or "in".
- the direction boundaries which constraint the values of the initial set over the corresponding direction

![Directions & Initial Set](images/directions.png)

For instance, in the above figure, we defined three directions, i.e., *s*, *i*, and *r*. The parallelotope edges will be parallel to the Cartesian axes defined by the variables *s*, *i*, and *r*. The directions selectors and the boundaries define the initial set to be ![formula](https://render.githubusercontent.com/render/math?math=\{(s, i, r)\,|\, s \in [0.2, 0.3] \land i \in [0.001, 0.1] \land r \in [0.7, 0.8]\}).

#### The "_Template_" button

The button "_Directions and Initial set_" opens a new window in which the axes of each bundle parallelotope can be set. By default, the directions are distributed over the bundle parallelotopes in groups of $n$ where $n$ is the number of the system variables.  TIf users want to define a parallelotope using specific directions, they must specify a template. This is done by selecting $n$ different direction identifiers in a row.

<img src="images/templates.png" alt="Template" style="zoom: 50%;" />



### Reachability

This block sets the number of epochs to be produced during the reachability analysis (*"Reachability steps"*) and the maximum length of the parallelotope edges involved in bundles ("*Max bundle magnitude*"). 

Whenever the length of a parallelotope edge passes the maximum admitted length, the parallelotope is automatically split in two parallelotopes to preserve the constraint on the lengths. 

The parameter specified in this block is also used during the synthesis analysis.

### Synthesis

This block exclusively appears when the user selected synthesis in the header selector. It defines an STL specification for the system and declares the maximum number of parameter splits admitted during the synthesis.

![Specification](images/specification.png)



### Plots

After pressing the button "_Plot_" a new window appears. On the left, users see the 2D/3D plot of the analysis results. On the right, they can:

- select whether to represent the reachability set or the parameter set if available
- decide between a 2D or a 3D plot
- choose between a video of the trajectories or a non-time-dependent representation of the reachability set ![Video](images/reachability_video.png)
- represent in different colours splitted parameter sets and the corresponding reachability sets (only if synthesis analysis required splits) ![3D Parameter representation](images/3Dparameters.png)
- Filter the splitted parameter sets to be plotted (only if synthesis analysis required splits) ![Plot of the filtered parameter set](images/3Dparameters_filtered.png) ![2D plot of the reachability set](images/reachability_filtered.png)
- the variables to be used as plots axes