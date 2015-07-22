The Automatic Topology Generator (ATG) is a MATLAB tool to graphically design a MOWE array and automatically generate all required configuration and topology files, saving developers a lot of tedious, error-prone work. The tool is particularly useful when dealing with predefined arrays, i.e., when the array topology is predefined in the module firmware. The output header file "topology.h" is used in the firmware to setup module part number, port swap configuration, and array topology for routing and inter-array communication routines.

### How to use the tool?
Run the file "topogen.m".

### Available commands:
- `help` List of available commands.

- `size` Define module's optical resolution size (20mm/30mm).

    *Example*:

        `size 20mm`

        `size 30mm`

- `hexamode` Define hexagon module orientation: horizontal or vertical (h/v).

    *Example*:


**Notes**:
- The tool currently does not support pentagon modules.
- The tool currently does not support curved arrays.