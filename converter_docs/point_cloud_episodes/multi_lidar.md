# Multi-lidar recording

# Overview

Import a multi-lidar recording as point cloud episodes: several lidars, optionally cameras and the vehicle's motion, over one stretch of time, described by one `calibration.json`.

By default each lidar becomes its own episode, with its points as recorded. Three options in `calibration.json`, all off by default, merge the lidars into one 360° point cloud, refine the lidar mounts from the recording, and colour the points from the cameras.

# Format description

**Supported point cloud formats:** `.pcd` (a folder of files, one spin per file; ascii, binary or binary_compressed) and `.parquet` (one table per lidar, one row per spin, Draco-encoded point clouds)<br>
**Cameras (optional):** a folder of images, or a video with a table of its frame times<br>
**Vehicle motion (optional):** a pose table, `.csv` or `.parquet`<br>
**With annotations:** No (episodes start empty)<br>
**Supported annotation format:** Not applicable.<br>
**Grouped by:** Recording and lidar (a dataset for each episode).<br>
**Python SDK:** `pip install "supervisely[multi-lidar]"`<br>
**Data structure:** Information is provided below.

# Input files structure

Both directory and archive (`.zip`, `.tar`, `.tar.gz`) are supported. One recording is one folder with a `calibration.json`; an upload may hold several recordings.

**Recommended directory structure:**

```text
📦my_drive (folder or archive)
├──📂calibration
│  └──📜calibration.json (or my_drive/calibration.json)
├──📂lidar
│  ├──📂roof (a folder of PCD files, one spin per file)
│  │  ├──📄1700000000.050000.pcd
│  │  └──📄...
│  └──📄front.parquet (or one Parquet table, one row per spin)
├──📂camera (optional)
│  ├──📂front (a folder of images)
│  │  ├──🏞️1700000000.030000.jpg
│  │  └──🏞️...
│  └──📂rear
│     ├──🎬rear.mp4 (or a video ...)
│     └──📄rear.timestamps.parquet (... and its frame times)
└──📂ego_motion (optional)
   └──📄poses.csv (vehicle poses, .csv or .parquet)
```

File and folder names are free: `calibration.json` points to them. Paths in it are relative to the recording folder: the folder of `calibration.json`, or its parent when `calibration.json` is in a folder named `calibration`.

- **Times:** one clock for the whole recording (lidars, cameras, ego motion), any epoch, in `time_unit`. A PCD file's name is its spin's time (the middle of the spin); an image's name is its capture time. A spin, point, image or video frame whose time is blank or not a number is left out; hidden files such as macOS `._` files are ignored.
- **Parquet spins:** columns `spin_start_timestamp`, `spin_end_timestamp` and `draco_encoded_pointcloud` (points in the lidar frame, metres).
- **Video frame times:** a `.parquet` or `.csv` table, one row per video frame, in order.
- **Ego motion:** columns `timestamp, x, y, z, qx, qy, qz, qw` (vehicle to world pose, metres), optionally `vx, vy, vz`. Found as the only `.parquet`/`.csv` in `ego_motion/`, or named by `"ego_motion"` in `calibration.json`.

### `calibration.json`

```json
{
  "import_options": {
    "merge_lidars": false,
    "refine_calibration": false,
    "colorize_from_cameras": false,
    "time_unit": "us"
  },
  "lidars": {
    "roof": {
      "points": "lidar/roof",
      "extrinsics_lidar_to_vehicle": {"quaternion_xyzw": [0, 0, 0, 1], "translation_m": [0.0, 0.0, 1.95]}
    },
    "front": {
      "points": "lidar/front.parquet",
      "extrinsics_lidar_to_vehicle": {"matrix": [[1,0,0,2.55],[0,1,0,0],[0,0,1,0.55],[0,0,0,1]]}
    }
  },
  "cameras": {
    "front": {
      "images": "camera/front",
      "intrinsics": {"fx": 762.7, "fy": 762.7, "cx": 640.0, "cy": 360.0, "distortion": [-0.08, 0.01, 0.0, 0.0, 0.0]},
      "extrinsics_camera_to_vehicle": {"quaternion_xyzw": [0.5213, -0.5213, 0.4777, -0.4777], "translation_m": [1.3, 0.0, 1.6]}
    },
    "rear": {
      "video": "camera/rear/rear.mp4",
      "frame_timestamps": "camera/rear/rear.timestamps.parquet",
      "intrinsics": {"fx": 762.7, "fy": 762.7, "cx": 640.0, "cy": 360.0},
      "extrinsics_camera_to_vehicle": {"quaternion_xyzw": [-0.4777, -0.4777, 0.5213, 0.5213], "translation_m": [-1.6, 0.0, 1.6]}
    }
  },
  "ego_motion": "ego_motion/poses.csv"
}
```

- `lidars` (required): each lidar's `points` (a folder of PCD files or a `.parquet` file) and `extrinsics_lidar_to_vehicle`. Auto Import recognises a file named exactly `calibration.json` whose `lidars` is not empty and every lidar has its extrinsics. Other keys in the file are ignored.
- `cameras` (optional): `images`, or `video` with `frame_timestamps`; `intrinsics` (OpenCV pinhole `fx`, `fy`, `cx`, `cy` in pixels, optional `distortion`, and `width`/`height`: the image size the intrinsics are for, scaled to the images when they differ); `extrinsics_camera_to_vehicle` (camera in the OpenCV optical frame: x right, y down, z forward); optional `mask` image of your own vehicle (white = vehicle).
- Extrinsics are sensor to vehicle (`p_vehicle = R · p_sensor + t`): `quaternion_xyzw` with `translation_m`, or a 4×4 or 3×4 `matrix`. One vehicle frame for all sensors; recommended x forward, y left, z up, metres.

### Import options

All optional, in `import_options`. Unknown keys or wrong types are refused with a message naming the key.

| Key | Default | What it does |
| --- | --- | --- |
| `merge_lidars` | `false` | `true`: one episode per recording, every frame is all lidars merged into one 360° point cloud in the vehicle frame. `false`: one episode per lidar, PCD files uploaded unchanged. |
| `refine_calibration` | `false` | `true`: fit each lidar's mount from the recording (where the lidars see the same surfaces) and use the fitted mounts. The corrections per lidar are reported in the task log, the task output and the dataset's custom data. Needs 2 or more lidars. Needs vehicle poses covering at least 3 frames: without them the mounts are kept as given and the task log says why. |
| `colorize_from_cameras` | `false` | `true`: give every point an RGB colour from the cameras (labeling tool: Color mode → RGB). Points no camera sees keep a grey from their intensity. |
| `time_unit` | `"us"` | Unit of every time in the recording: `s`, `ms`, `us`, `ns`. |
| `reference_lidar` | first lidar listed | The lidar whose spins set the merged episode's frames. |
| `trusted_lidars` | none | Lidars whose given mounts the refinement holds exactly. By default the reference lidar is held. |
| `camera_time_column` | `"timestamp"` | Column of a video's frame-time table to use. |
| `colorize_cameras` | all cameras | Cameras used for colouring (the others are still attached as photos). |
| `max_range_m` | none | Drop points farther than this from their lidar. |

# What the import creates

- **Default:** an episode per lidar, named after the lidar (`<recording> <lidar>` when there are several recordings). Frames are its spins in time order, points in the lidar's own frame.
- **`merge_lidars`:** one episode named after the recording folder, one frame per spin of the reference lidar. Each other lidar adds its spin nearest in time, within half a reference period. With ego motion, every point is moved to where it was at the frame's time.
- **Cameras** are attached to every frame as photo context: each camera's frame nearest in time, with its extrinsic and intrinsic matrices. Images with lens distortion are undistorted.
- One episode goes into the dataset you import into; several get a nested dataset each. The dataset description says what was done.
- Labels are not imported. There is no automatic own-vehicle mask, and moving objects can look doubled where lidars capture them at different moments. Refinement fits the lidars to each other; cameras keep their given extrinsics.

# Useful links

- <a href="https://docs.supervisely.com/import-and-export/import/supported-annotation-formats/pointcloud_episodes/multi_lidar" target="_blank">[Supervisely Docs] Multi-lidar recording format</a>
- <a href="https://docs.supervisely.com/use-cases/automotive/multi-lidar-fusion" target="_blank">[Supervisely Docs] Multi-lidar fusion</a>
- <a href="https://ecosystem.supervisely.com/apps/main-import" target="_blank">[Supervisely Ecosystem] Auto Import</a>
