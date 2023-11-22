InsideMaps UE Pipeline Documentation


Plugin Structure
├── Content - Plugin asset files
│   ├── Batch - Batch files
│   ├── Configurator - Everything configurator related
│   ├── MtlFnc - Material functions
│   ├── Mtls - Materials
│   ├── Presets - Collection of presets
│   ├── ProjectSettings - Project settings
│   ├── Python - Collection of python scripts
│   ├── RenderSettings - Render settings
│   └── TemplateProjects - Template projects
├── Resources - Plugin icons
└── .uplugin - Plugin descriptors


Spawn asset?
When ON should import directly into level, OFF just loads assets to the CONTENTS BROWSER
Camera Importer
Looks for waypoints.json file to place all the cameras in the room, adds each camera to it's sequencer, loads each sequencer into the Movie Render Queue & loads render preset for pano rendering

