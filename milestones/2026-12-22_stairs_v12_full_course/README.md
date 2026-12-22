# stairs_v12_full_course

First complete run of the new course (hurdle lane replaces beam/stones): deployed stack with GENERAL swapped for athletic v12 steady-stairs (H100, 3000 it, smoothness/foot-slip/soft-landing rewards). 100 % route vs 51 % for the deployed stack, course 811.9 s, 1 fall recovered, plates 11/24, all 4 doors, crate 0.34 m, zero applied forces.

![preview](preview.gif)

| | |
|---|---|
| Date (UTC) | 2026-12-22T14:04Z |
| GNDM commit | `e93b7dc` |
| Policy config | `.agents/milestones/eval/c_stairs12.yaml` |
| Seed | 0 |
| Result | score={'score': 40.0, 'raw_score': 50.68, 'cap': 40.0, 'blocks': {'accuracy': 0.837, 'speed': 0.589, 'precision': 0.127, 'stability': 0.043, 'manipulation': 1.0}, 'terms': {'hit': 1.0, 'plate_coverage': 0.458, 'stance': 1.0, 'sprint': 0.884, 'course': 0.462, 'beam': 0.0, 'stones': 0.0, 'lateral': 0.0, 'heading': 0.634, 'no_fall': 0.0, 'tilt': 0.142, 'spikes': 0.0, 'rail': 0.0}}, completed=True, route_fraction=1.0, sim_time_s=812.78, exit_reason=route complete |

Full run: [run.mp4](run.mp4) · still: [still.png](still.png) · final frame: [result.png](result.png)

Zero `qfrc_applied` / `xfrc_applied`: the robot moves only through its own joint torques.
