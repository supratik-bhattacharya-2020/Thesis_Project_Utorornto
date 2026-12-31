# Synthetic Two-Phase Material Dataset Generation (Blender)

Blender Python (`bpy`) scripts for generating photorealistic synthetic images and binary phase-segmentation masks of two-phase material systems, developed as thesis research at the University of Toronto's Matter Lab under the supervision of Dr. Sagi Eppel.

## What the scripts generate

Each scene places a 5x5x5 cube centered at `(0, 0, 2.5)` on a 10x10 ground plane and assigns a procedural two-phase material (`Mix Shader`) split across a randomized boundary:

1. **Procedural phase interface:** A shader node graph combines `Texture Coordinate` (object coordinates) with randomized procedural textures (`Noise`, `Musgrave` with `MULTIFRACTAL`/`FBM`/`HETERO_TERRAIN`, or `Voronoi` with `EUCLIDEAN`/`MANHATTAN`/`CHEBYCHEV` distance), rotates the coordinate mapping 90 degrees around the Y axis, mixes a `Gradient Texture` with a second procedural texture, and thresholds the blend through a `ColorRamp` with randomized stop positions into the `Mix Shader` factor.
2. **Material rendering:** The two phases are shaded either with pairs of physically based rendering (PBR) texture sets (Diffuse/Color, Roughness, Normal, and Displacement maps loaded onto two `Principled BSDF` nodes), randomized built-in shaders (`Glass`, `Diffuse`, `Emission`, `Principled`, `Glossy`), or one transparent `Glass BSDF` layer paired with a PBR layer.
3. **Pixel-level phase masks (on the `large_scale_dataset` branch):** Before rendering each PBR pair, `annotate_graph()` swaps the two `Mix Shader` inputs to white `(0.8, 0.8, 0.8, 1.0)` and black `(0.0, 0.0, 0.0, 1.0)` `Diffuse BSDF` shaders, renders two opposite passes (`ann1.png`, `ann2.png`), and uses `cv2.subtract` to save separate binary masks for the two phases alongside the composite PNG image.

A sample rendered dataset is available on [Google Drive](https://drive.google.com/drive/folders/10eAnbm4eHnkoIeNKqnkG19xnLS-TfWEN?usp=sharing).

## Repository structure

### `main` branch (prototype and single-layer transparent scripts)

| File | Purpose |
|---|---|
| `pbr_basics.py`, `pbr_v2.py` | Early prototypes loading a single Poly Haven PBR texture set (`*diff*`, `*rough*`, `*nor*`, `*disp*`) onto a cube's `Principled BSDF`. |
| `randomized_layers.py` | Builds the plane, cube, and two-phase `Mix Shader` node graph with randomly chosen shader types and noise-driven boundary. |
| `randomized_interface.py` | Extends `randomized_layers.py` to randomize procedural texture types (`Noise`, `Musgrave`, `Voronoi`) and `ColorRamp` positions. |
| `data_set_creation.py` | Iterates over Poly Haven texture directories (`*blend*`), assigns pairs `(i, j)` to the two `Principled BSDF` layers of `base_material2.001`, and renders PNGs. |
| `pbr_onelayer_transparent.py`, `updated_graph.py` | Initialize a two-phase graph combining a `Glass BSDF` layer with a `Principled BSDF` layer (`updated_graph.py` adds randomized interface textures and `ColorRamp` positions). |
| `data_set_creation_transparent_layer.py`, `data_set_creation_transparent_layer_updated.py` | Render one transparent layer paired with each Poly Haven PBR directory (`_updated.py` expects the `Bump` + `Normal Map` + `Displacement` wiring shown in `updated_node_graph.png`). |
| `annotation.py` | Minimal standalone OpenCV script demonstrating `cv2.subtract` between two renders. |
| `updated_node_graph.png` | Reference screenshot of the Blender Shader Editor node graph (`base_material2.017`) showing the `Normal Map` and `Displacement` -> `Bump` wiring. |

### `large_scale_dataset` branch (latest annotated and Blender 3.0 pipelines)

The newest dataset-generation scripts live on the `large_scale_dataset` branch (not yet merged into `main`) and switch from Poly Haven to AmbientCG texture naming (`*Color*`, `*Rough*`, `*NormalGL*`, `*Displacement*`):

| Path on `large_scale_dataset` | Purpose |
|---|---|
| `data_set_creation_v7.py` | Adds `edit_graph()` to randomize the procedural interface textures and `ColorRamp` for every texture pair `(i, j)`. |
| `dataset_with_annotation1/node_graph_creation.py` and `data_set_creation_annotation.py` | Adds white/black `Diffuse BSDF` nodes and `annotate_graph()` to render RGB images and OpenCV-subtracted phase masks for Blender 2.x (`Principled BSDF` Roughness at `inputs[7]`). |
| `dataset_creation_blender3.0/node_graph_creation.py` and `data_set_creation.py` | Updated for Blender 3.0 (`Principled BSDF` Roughness at `inputs[9]`, material name `base_material2`, lookup of `Displacement` node by name) and writes outputs into separate `images/` and `annotations/` directories. |

## Prerequisites

- **Blender** with its bundled Python (`bpy`): Blender 3.0 for `large_scale_dataset:dataset_creation_blender3.0/`, or Blender 2.x for the older scripts on `main` and `dataset_with_annotation1/`.
- **Node Wrangler** add-on enabled in Blender (for `Ctrl+Shift+T` PBR texture setup).
- **OpenCV (`cv2`)** installed inside Blender's bundled Python environment (required for `annotation.py` and the `large_scale_dataset` annotation scripts; see [this Blender StackExchange guide](https://blender.stackexchange.com/a/122337)).
- **PBR texture sets** downloaded from [Poly Haven](https://polyhaven.com/textures) (for `main` scripts, expecting `*blend*/textures/` directories) or [AmbientCG](https://ambientcg.com) (for `large_scale_dataset` scripts, expecting `*JPG*` directories containing `*Color*`, `*Rough*`, `*NormalGL*`, and `*Displacement*` files).

## How to run

The scripts are intended to be executed from Blender's **Scripting** workspace (paste or open the script and click **Run Script**). For the latest annotated pipeline on the `large_scale_dataset` branch:

1. **Check out the pipeline branch** (`git checkout large_scale_dataset`) and choose `dataset_creation_blender3.0/` (Blender 3.0) or `dataset_with_annotation1/` (Blender 2.x).
2. **Initialize the scene and shader graph:** Delete the default cube in Blender, then run `node_graph_creation.py`. This creates the plane, cube, `base_material2` node graph, and the white/black `Diffuse BSDF` annotation shaders.
3. **Wire the initial PBR image nodes manually:** In the **Shading** workspace, select each `Principled BSDF` node and press `Ctrl+Shift+T` to load any valid PBR texture set. Disconnect the auto-generated `Displacement` node output from `Material Output`, add a `Bump` node, connect `Normal Map` -> `Bump` (`Normal`), and connect `Bump` -> `Principled BSDF` (`Normal`). For `dataset_with_annotation1/` (and `data_set_creation_transparent_layer_updated.py`), connect the displacement image directly to `Bump` (`Height`, `inputs[2]`), as shown in `updated_node_graph.png`; for `dataset_creation_blender3.0/`, keep the `Displacement` node present with the displacement image wired to its `Height` input (`inputs[0]`), since `get_materials()` looks up the `Displacement` node by name.

   ![Reference Blender shader node graph](updated_node_graph.png)

4. **Update hardcoded paths and material names:** Edit the texture directory, output directory, and material name in the dataset script before running. The checked-in scripts reference `/home/supratik/Pictures/blender_progression/...` and expect specific material names (`base_material2` in `dataset_creation_blender3.0/data_set_creation.py`, `base_material2.001` in `dataset_with_annotation1/data_set_creation_annotation.py`, and `base_material2.017` in `data_set_creation_transparent_layer_updated.py`).
5. **Render the dataset:** Run `data_set_creation.py` (Blender 3.0) or `data_set_creation_annotation.py` (Blender 2.x) to iterate through all pairs of PBR texture directories, randomize the interface per pair, render the annotation masks, and render the RGB PNGs.

## Known caveats in the current scripts

- **Hardcoded paths and material names:** Local `/home/supratik/...` paths and Blender material names are hardcoded in each script and must be edited for your environment.
- **Blender version sensitivity:** `Principled BSDF` socket indices are accessed by position (`inputs[7]` vs `inputs[9]` for Roughness; `inputs[20]` for Normal in Blender 2.x scripts), so newer Blender versions with different socket layouts require updating those indices.
- **Early prototype notes:** `pbr_v2.py` swaps `ni_file` and `ri_file` when assigning roughness and normal images. In `annotate_graph()`, `cv2.subtract(image1, image2)` is saved with the `annotation_lower_` prefix and `cv2.subtract(image2, image1)` with `annotation_upper_`; verify mask-to-phase orientation before downstream training.
- **Render sleep intervals:** The batch rendering loops include `time.sleep(10)`–`time.sleep(30)` pauses between renders to reduce memory pressure on low-RAM machines.

