# Agent Files

### Description

Import data to Sueprvisely from your agent (local machine, server, etc).

### Overview

If you have a large amount of data on your computer that you want to upload, you can connect your machine to Supervisely and symlink or simply copy these data into a specific directory on your computer that is mounted to the agent. They will then appear in Team Files -> Supervisely Agents.
From there, you can select your data, and the auto-import application will upload them to Supervisely.

> If you don't have any agent, you can connect your computer with GPU to the platform and use it for model training, inference, and evaluation ✨ for FREE. It is as simple as running a single command in the terminal on your machine. Check out our YouTube tutorials: for <a href="https://www.youtube.com/watch?v=WR9qrPTn2X8" target="_blank">Windows</a> or <a href="https://www.youtube.com/watch?v=aO7Zc4kTrVg" target="_blank">Linux/MacOS</a>.

Select folder or an archive with data within your agent folder and press the RUN button. Supervisely will handle the rest: detecting the data format, validating, and uploading.
When uploading to an existing project, Supervisely will automatically validate and merge classes, tags, and annotations.

<div style="display: grid; grid-template-columns: auto 1fr; grid-column-gap: 5px; grid-row-gap: 10px; grid-auto-rows: auto;">
  <b style="font-weight: 600; flex: none;" class="mr5">Point clouds format:</b>
  <span><code>.pcd</code>, <code>.pcap</code>, <code>.parquet</code></span>

<b style="font-weight: 600; flex: none;" class="mr5">Annotation formats:</b>
<span>
<a href="https://docs.supervisely.com/import-and-export/import/supported-annotation-formats/pointcloud_episodes/point_clouds_episodes" data-modal-href="https://raw.githubusercontent.com/supervisely-ecosystem/import-wizard-docs/master/converter_docs/point_cloud_episodes/point_cloud_episodes.md" data-key="sly-open-modal" data-modal-event="open-md-modal" >PCD format point clouds</a><span> | </span>
<a href="https://docs.supervisely.com/import-and-export/import/supported-annotation-formats/pointcloud_episodes/supervisely" data-modal-href="https://raw.githubusercontent.com/supervisely-ecosystem/import-wizard-docs/master/converter_docs/point_cloud_episodes/supervisely.md" data-key="sly-open-modal" data-modal-event="open-md-modal" >Supervisely format</a><span> | </span>
<a href="https://docs.supervisely.com/import-and-export/import/supported-annotation-formats/pointcloud_episodes/lyft" data-modal-href="https://raw.githubusercontent.com/supervisely-ecosystem/import-wizard-docs/master/converter_docs/point_cloud_episodes/lyft.md" data-key="sly-open-modal" data-modal-event="open-md-modal" >Lyft format</a><span> | </span>
<a href="https://docs.supervisely.com/import-and-export/import/supported-annotation-formats/pointcloud_episodes/nuscenes" data-modal-href="https://raw.githubusercontent.com/supervisely-ecosystem/import-wizard-docs/master/converter_docs/point_cloud_episodes/nuscenes.md" data-key="sly-open-modal" data-modal-event="open-md-modal" >nuScenes format</a> <span> | </span>
<a href="https://docs.supervisely.com/import-and-export/import/supported-annotation-formats/pointcloud_episodes/nuscenes" data-modal-href="https://raw.githubusercontent.com/supervisely-ecosystem/import-wizard-docs/master/converter_docs/point_cloud_episodes/nuscenes.md" data-key="sly-open-modal" data-modal-event="open-md-modal" >KITTI-360 format</a>
<span> | </span>
<a href="https://docs.supervisely.com/import-and-export/import/supported-annotation-formats/pointcloud_episodes/seyond_pcap" data-modal-href="https://raw.githubusercontent.com/supervisely-ecosystem/import-wizard-docs/master/converter_docs/point_cloud_episodes/seyond_pcap.md" data-key="sly-open-modal" data-modal-event="open-md-modal" >Seyond lidar .pcap</a>
<span> | </span>
<a href="https://docs.supervisely.com/import-and-export/import/supported-annotation-formats/pointcloud_episodes/multi_lidar" data-modal-href="https://raw.githubusercontent.com/supervisely-ecosystem/import-wizard-docs/master/converter_docs/point_cloud_episodes/multi_lidar.md" data-key="sly-open-modal" data-modal-event="open-md-modal" >Multi-lidar recording</a>
</span>
</span>

<div class="entity-size-limits-row"></div><div></div>
</div>
