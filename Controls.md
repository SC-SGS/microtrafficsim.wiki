This page details the keyboard and mouse-controls for the specific components of this program, as well as the main _UI_, _Map Viewer Example_, and the _Simulation Example_.

**Note:** As of now, some of the described functionality may only be available in the `wip/serialization` branch.

# Common Controls
## Movement

|                         Input                        | Action   |
|:----------------------------------------------------:|----------|
| <kbd>Right Mouse Down</kbd> + <kbd>Mouse Drag</kbd>  | Move map |
| <kbd>Middle Mouse Down</kbd> + <kbd>Mouse Drag</kbd> | Move map |

# Components and Overlays
## Scenario Area Overlay
### Selection

Pressing <kbd>Ctrl</kbd> in combination with any of the following input options will keep the previously selected elements selected, not doing so will reset the selection. Vertices can only be selected (and modified) after the respective area has been selected.

| Input                                                                          | Action                                                  |
|:------------------------------------------------------------------------------:|---------------------------------------------------------|
| <kbd>Right Mouse Click</kbd>                                                   | Select area or vertex of (selected) area beneath cursor |
| <kbd>Left Mouse Down</kbd> + <kbd>Mouse Drag</kbd> + <kbd>Mouse Release</kbd>  | Select multiple areas using a selection-rectangle       |

### Area and Vertex Modification

The Property Window can be used to change specific properties of the selected areas. It will open automatically upon selection.

|                                 Input                                 | Action                                                                                                                                             |
|:---------------------------------------------------------------------:|----------------------------------------------------------------------------------------------------------------------------------------------------|
|          <kbd>Right Mouse Down</kbd> + <kbd>Mouse Drag</kbd>          | Move the vertex beneath the cursor (if any) and reset selection                                                                                    |
| <kbd>Ctrl</kbd> + <kbd>Right Mouse Down</kbd> + <kbd>Mouse Drag</kbd> | Move the selected areas (if the cursor is over an area) or the selected vertices (if cursor is over a vertex), keep selection                      |
|            <kbd>Shift</kbd> + <kbd>Right Mouse Click</kbd>            | Create a new vertex, either starting a new area or adding it to an existing area if the cursor is close to the edge of a selected area (indicated) |
|                           <kbd>Delete</kbd>                           | Remove selected vertices, if any, else remove selected areas (if any). Any area with less than 3 vertices will be removed automatically            |

# Interface Specific Controls
## Main UI

|          Input          | Action                                                              |
|:-----------------------:|---------------------------------------------------------------------|
| <kbd>M</kbd>            | Load/ask for interrupting parsing a map                             |
| <kbd>N</kbd>            | Open window for setting parameters of a new scenario                |
| <kbd>,</kbd>            | Open window for updating parameters of a currently running scenario |
| <kbd>Space</kbd>        | Run/Pause simulation                                                |
| <kbd>&rightarrow;</kbd> | Advance simulation one step                                         |

## Map Viewer Example

|                      Input                     | Action                                |
|:----------------------------------------------:|---------------------------------------|
| <kbd>Esc</kbd> or <kbd>Q</kbd>                 | Close application                     |
| <kbd>W</kbd> or <kbd>Ctrl</kbd> + <kbd>S</kbd> | Save map as binary file               |
| <kbd>E</kbd> or <kbd>Ctrl</kbd> + <kbd>O</kbd> | Open OpenStreetMap XML or binary file |
| <kbd>C</kbd>                                   | Reset (center) view                   |

## Simulation Example

|                      Input                     | Action                                |
|:----------------------------------------------:|---------------------------------------|
| <kbd>Esc</kbd> or <kbd>Q</kbd>                 | Close application                     |
| <kbd>W</kbd> or <kbd>Ctrl</kbd> + <kbd>S</kbd> | Save map as binary file               |
| <kbd>E</kbd> or <kbd>Ctrl</kbd> + <kbd>O</kbd> | Open OpenStreetMap XML or binary file |
| <kbd>C</kbd>                                   | Reset (center) view                   |
| <kbd>Space</kbd>                               | Run/Pause simulation                  |
| <kbd>&rightarrow;</kbd>                        | Advance simulation one step           |
| <kbd>R</kbd>                                   | Reset simulation                      |