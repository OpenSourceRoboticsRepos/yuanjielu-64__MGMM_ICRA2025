# CLAUDE.md

## What it is

C++ code of *Multi-Goal Motion Memory* (ICRA 2025, arXiv 2407.11399). A car (or a snake of trailers) must visit 4, 9 or 16
goals in a 50 x 50 m world. A network (not released) picks, for each pair of goals, five earlier paths that should fit the new
obstacles. The planner samples a roadmap around these paths, orders the goals with LKH and grows a motion tree along the roadmap.

## Names

- `UseMP Dromos` in this repository is the paper's method (MGMM).
- The paper's baseline DROMOS is planner `Juve` of the authors' other repository, `yuanjielu-64/DROMOS_ICRA2025`;
  SequentialRRT is planner `RRT` there.
- `UseMP Juve` in this repository runs on the memory roadmap and is not the baseline of the paper.

## Layout

- `src/Programs/RunPlanner.cpp`: command line program, one problem, appends one line to `PlannerStatsFile`.
- `src/Components/Scene2D.cpp`: reads obstacles, `data/PredictLabel/<scene>_<grid>/predict_label_<id>.txt` (five path numbers
  and five lengths per goal pair) and the paths in `data/path/<scene>_<grid>/<i>_<j>/<number>.txt`.
- `src/Components/DecompositionPRM.cpp`: roadmap around the predicted paths. `src/Planners/Dromos.cpp`: motion tree.
- `src/Components/TourGeneratorLKH.cpp`: calls `LKHs/LKH` with fixed file names, so use one folder per process.
- `data/Results/Dromos*.txt`: result rows of the authors. Column 1 is the run time (column 2 search + column 3 roadmap),
  column 9 the distance.
- `model/*/*.so`: treelite models, never loaded by the code.

## Build and run without Docker

README steps, with treelite 3 (version 4 has no `c_api_runtime.h`) and `/usr/local/lib/lib_lightgbm.so`. No display is needed for
`RunPlanner`; `GRunMP` opens a GLUT window.

## Docker

- `Dockerfile`: Ubuntu 20.04, g++ 9.4, both repositories, non-root user.
- `docker/demo/run_demo.py`: alternates both planners, applies the paper's statistic (middle 50 % by run time) and compares
  with Figs. 4 and 5. Settings: `CAR`, `SNAKE`, `RRT`, `JUVE` (problems per cell), `OUT_DIR`.

LKH is free for academic and non-commercial use only.

No prebuilt image is published: it would contain LKH and source files marked "All Rights Reserved". Build it from the Dockerfile.
