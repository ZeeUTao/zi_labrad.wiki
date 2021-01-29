
## wiring

- Trigger from zurich QA to HD should be connected.

- 4x2 mode of HD require 4 trigger from QA, 1x8 mode require 1 trigger at port #1

- 2x4 mode is not considered in present version, maybe there are some bugs



## labone UI setup

- Set `device\Configuration\Reference Clock\Source `  as `External` 

  If the labone failed to find external clock, the setting will become `Internal` automatically. After you fix the problem of clock, you should change the source as `External` manually. 

