# Animation Timeline Editor

A simple, self-contained HTML/CSS/JS web app for creating and editing timelines and keyframe animations. This tool is built as a single `index.html` file, making it easy to use and modify. It's designed for scenarios like cutscene creation, animation sequencing, or any event-based timeline editing.

## Features

  * **Dynamic Tracks & Nodes:** Add, edit, and delete tracks and nodes on the timeline.
  * **Keyframe Editor:** Open any node to edit its properties. Add keyframes for properties like position, rotation, FOV, or any custom data.
  * **Visual Controls:** Zoom in and out of the timeline.
  * **Project Management:**
      * **New Project:** Start a fresh, blank project.
      * **Save/Load JSON:** Save your entire timeline structure to a `.json` file and load it back in later.
      * **Show JSON:** View the raw JSON data of your current project in a modal.
  * **Self-Contained:** The entire application (HTML, CSS, and JavaScript) is in a single `index.html` file.

## Basic Usage

1.  **Project Controls:**
      * Use **"New Project"** to start a blank timeline.
      * Use **"Save JSON"** to download your current project.
      * Use **"Load JSON"** to open a `.json` file you saved previously.
2.  **Adding Tracks & Nodes:**
      * Click **"Add Track"** to create a new horizontal track.
      * Click **"Add Node"** to add a new clip to a track. You will need to select which track to add it to, give it a name, type, and start/end time.
3.  **Editing Tracks & Nodes:**
      * **To Edit a Track:** Click on the track's name (header) on the left. It will become selected. Then, click the **"Edit Track"** button (top right) to rename or delete it.
      * **To Edit a Node:** Click on a node clip in the timeline. It will become selected. Then, click the **"Edit Node"** button (top right) to change its name, start/end time, or delete it.
4.  **Using the Keyframe Editor:**
      * **Open:** Simply click a node clip to open the Keyframe Editor panel at the bottom.
      * **Add Property:** Click **"Add Property"** to define a new animatable property (e.g., "Intensity", "Color.R"). You must give it a name and a data type (float, integer, string, boolean).
      * **Add Keyframe:** Click **"Add Keyframe"** to create a new keyframe for a specific property at a specific time.
      * **Edit Keyframe/Property:** Select a property or keyframe by clicking on it. Click the **"Edit Property"** or **"Edit Keyframe"** button to modify or delete it.
      * **Selection:**
          * Selecting a property deselects any keyframe.
          * Selecting a keyframe deselects any property.
          * Double-click a selected property or keyframe to deselect it.

## How It Works (For Developers)

The entire application logic is contained within the `<script>` tag in `index.html`.

### Core Data Model

The entire state of the timeline is stored in the `timelineData` JavaScript array. Its structure is:

```
timelineData = [
    {
        id: 1,
        trackName: "Main Camera",
        nodes: [
            {
                id: 101,
                name: "Fly-through",
                type: "Camera",
                startTime: 0.00,
                endTime: 10.00,
                data: {
                    properties: [
                        {
                            name: "Position.X",
                            type: "float",
                            keys: [
                                { time: 0.0, value: -50 },
                                { time: 8.0, value: 100 }
                            ]
                        },
                        // ... other properties
                    ]
                }
            },
            // ... other nodes
        ]
    },
    // ... other tracks
];
```

### Rendering

The application follows a simple rendering pattern:

1.  A central function, `renderAll()`, is called whenever data changes.
2.  `renderAll()` reads the `timelineData` array and the current state (e.g., `pixelsPerSecond`, `selectedNodeInfo`).
3.  It completely rebuilds the HTML for the timeline ruler (`renderMainRuler()`) and all tracks (`renderTracks()`).
4.  If a node is selected, it also calls `renderKeyframeEditor()` to rebuild the keyframe panel.

### Modals

A simple modal system is included. Use the `showModal(htmlContent)` function to display any HTML content in a modal popup. All alerts and confirmation dialogs have been replaced with this system.

## Expanding the Feature Set

You can easily modify this project to add new features.

### 1\. Adding New Node Types

1.  **Add Logic:** Go to the `getDefaultDataForType(type)` function. Add a `case` for your new type (e.g., `case 'Audio'`). Return the default set of properties you want this node to have.
2.  **Add Styling:** Add a new CSS rule to style your node type in the timeline.
    ```css
    .mod-type-Audio { background-color: var(--some-color); }
    ```
3.  **Add to Modal:** Add your new type as an `<option>` in the `showAddNodeModal()` function.

### 2\. Adding New Property Types

1.  **Add Logic:**
      * Go to `createValueInput(type, value)` and add a `case` for your new type. Return the HTML for its input (e.g., a color picker).
      * Go to `parseValue(type, value)` and add a `case` to correctly parse the value from your new input.
2.  **Add to Modal:** Add your new type as an `<option>` in the `showAddPropertyModal()` and `showEditPropertyModal()` functions.
3.  **Add Styling:** You can add a CSS class for your new keyframe marker type (e.g., `.kf-marker.type-color`).

### 3\. Backend Integration

The "Save JSON" and "Load JSON" features can be easily adapted. Instead of downloading a file, you could `fetch` to send the `JSON.stringify(data)` payload to a server API to save it in a database, associating it with a user or project ID.