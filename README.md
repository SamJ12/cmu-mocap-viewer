# CMU Mocap Viewer

Browse all 2,548 clips of the CMU Graphics Lab motion-capture database on a low-poly mannequin, by category or search.

Live site: https://samj12.github.io/cmu-mocap-viewer/

## Pulling a clip by name
Each clip has a name like `02_01` (subject 2, take 1). The original BVH file is at:

`https://raw.githubusercontent.com/sfd158/cmu-mocap/master/data/<subject, 3 digits>/<name>.bvh`

e.g. `02_01` → https://raw.githubusercontent.com/sfd158/cmu-mocap/master/data/002/02_01.bvh

The full list with descriptions and categories is in `clips.json` (`clips[i] = [name, description, subject, byteOffset, frames, fps, categoryIndexes]`, category names in `cats`).

Data: CMU Graphics Lab Motion Capture Database (mocap.cs.cmu.edu), BVH conversion by B. Hahne (cgspeed). Free to use.
