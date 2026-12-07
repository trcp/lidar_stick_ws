# lidar_stick_ws

A workspace for doing two things with a Livox **MID-360** in a Dockerized ROS 2 Humble environment:

1. **Mapping**: build a 3D point cloud map with [GLIM](https://github.com/koide3/glim)
2. **Localization**: estimate the pose on that map with [lidar_localization_ros2](https://github.com/rsasaki0109/lidar_localization_ros2) (NDT)

Both a GPU version (CUDA 12.2) and a CPU version are supported.

## Layout

```
.
├── Dockerfile                          # ROS 2 Humble + GLIM + Livox SDK2 / driver + localization
├── compose.yaml                        # GPU version (requires NVIDIA Container Toolkit)
├── compose.cpu.yaml                    # CPU version
├── docker/ros_entrypoint.sh            # Entrypoint that sources the ROS environment
├── run_make_map.sh                     # Mapping (Livox driver + GLIM)
├── run_localization.sh                 # Localization (Livox driver + localization + RViz + rosbridge)
├── config/MID360_config.json           # MID-360 network settings (host IP / LiDAR IP)
├── config_glim/                        # GLIM config (GPU version)
├── config_glim_cpu/                    # GLIM config (CPU version)
├── lidar_stick_localization.launch.py  # Localization launch file (copied into the image)
├── lidar_stick_localization.yaml       # Localization parameters (copied into the image)
├── default.rviz                        # RViz config used during localization
├── dump/                               # GLIM output (/tmp/dump in the container)
├── lidar_stick_map/                    # Map used for localization (PCD + 2D occupancy grid)
└── lidar_stick_map_sample/             # Sample map
```

The Docker image (based on `koide3/glim_ros2:humble_cuda12.2`) includes:

- [Livox-SDK2](https://github.com/Livox-SDK/Livox-SDK2) / [livox_ros_driver2](https://github.com/Livox-SDK/livox_ros_driver2)
- [lidar_localization_ros2](https://github.com/rsasaki0109/lidar_localization_ros2) / [ndt_omp_ros2](https://github.com/rsasaki0109/ndt_omp_ros2)
- [pointcloud_to_2dmap](https://github.com/koide3/pointcloud_to_2dmap) (generates a 2D occupancy grid map from a PCD)
- nav2_map_server, rosbridge_server, RViz2, pcl-tools

## Requirements

- Ubuntu (a desktop environment if you want GUIs displayed via X11)
- Docker and Docker Compose v2
- GPU version only: NVIDIA driver and [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/)
- Livox MID-360 (connected to the host via wired Ethernet)

## Setup

### 1. Network settings

The container runs with `network_mode: host` because it talks to the MID-360 directly over UDP.
Edit the IP addresses in [config/MID360_config.json](config/MID360_config.json) to match your environment.

| Field | Default | Description |
| --- | --- | --- |
| `host_net_info.*_ip` | `192.168.1.5` | IP of the host NIC the MID-360 is connected to |
| `lidar_configs[0].ip` | `192.168.1.124` | IP of the MID-360 |

Assign the host NIC a static IP on the same subnet as the MID-360 (e.g. `192.168.1.5/24`).

### 2. Build the image

```bash
# GPU version
docker compose build
# CPU version
docker compose -f compose.cpu.yaml build
```

The GPU and CPU versions use the same image (`livox-mid360:humble`). They differ only in whether a GPU is assigned and which GLIM config is mounted (`config_glim` / `config_glim_cpu`).

`lidar_stick_localization.launch.py` and `lidar_stick_localization.yaml` are copied into the image at build time. **Rebuild the image after editing them.**

## Usage

Both scripts take `gpu` or `cpu` as an argument. If `DISPLAY` is set, they run `xhost +local:root` automatically to show GUIs.

### Mapping

```bash
./run_make_map.sh gpu   # or cpu
```

1. The Livox driver (`rviz_MID360_launch.py`) and GLIM (`glim_rosnode`) start.
2. Walk through the area you want to map while holding the MID-360. You can watch the map being built in the GLIM viewer.
3. Press `Ctrl-C` to stop. GLIM's results are saved to `./dump/`.

### Preparing the map for localization

Localization uses the following files in `lidar_stick_map/`:

| File | Purpose |
| --- | --- |
| `lidar_stick_map.pcd` | 3D point cloud map used for NDT matching |
| `map.png` / `map.yaml` | 2D occupancy grid map published as `/map` by `nav2_map_server` |

Example steps for producing these files from `dump/` (run inside the container):

```bash
docker compose run --rm livox bash   # add -f compose.cpu.yaml for the CPU version

# 1) Open /tmp/dump in GLIM's offline_viewer and export the points as PLY
ros2 run glim_ros offline_viewer
#    Open /tmp/dump via File > Open Map, then save to
#    /tmp/dump/lidar_stick_map.ply via File > Save > Export Points

# 2) Convert PLY to PCD
pcl_ply2pcd /tmp/dump/lidar_stick_map.ply /tmp/dump/lidar_stick_map.pcd

# 3) Generate the 2D occupancy grid map (map.png / map.yaml) from the PCD
pointcloud_to_2dmap --resolution 0.1 --map_width 1024 --map_height 1024 \
    /tmp/dump/lidar_stick_map.pcd /tmp/dump
```

Copy the resulting `dump/` into `lidar_stick_map/` to use it for localization:

```bash
cp -r dump/. lidar_stick_map/
```

### Localization

```bash
./run_localization.sh gpu   # or cpu
```

The following start inside the container. `Ctrl-C` stops all of them.

- Livox driver (`/livox/lidar`, `/livox/imu`)
- RViz2 (`default.rviz`)
- rosbridge_server (WebSocket, port `9090`)
- `lidar_stick_localization.launch.py`
  - `lidar_localization_node` (NDT_OMP)
  - static TF for `base_link -> livox_frame`
  - `nav2_map_server` + `lifecycle_manager` (`/map`)

The initial pose is the map origin (`initial_pose_*` = 0, heading 0). Either start from the position where mapping began, or set the initial pose with **2D Pose Estimate** in RViz.

#### Launch arguments

| Argument | Default | Description |
| --- | --- | --- |
| `map_path` | `/root/colcon_ws/lidar_stick_map/lidar_stick_map.pcd` | 3D point cloud map |
| `map_yaml` | `/root/colcon_ws/lidar_stick_map/map.yaml` | 2D occupancy grid map |
| `use_map_server` | `true` | Whether to publish `/map` |
| `cloud_topic` | `/livox/lidar` | Input point cloud topic |
| `imu_topic` | `/livox/imu` | IMU topic |
| `twist_topic` | `/twist` | Twist topic |
| `lidar_frame_id` | `livox_frame` | LiDAR frame |
| `localization_param_file` | `.../param/lidar_stick_localization.yaml` | Parameter file |
| `use_sim_time` | `false` | Set to `true` when playing back a rosbag |

#### TF

- `map -> base_link`: published by `lidar_localization_node` (`enable_map_odom_tf: false`, since this standalone setup has no odometry).
- `base_link -> livox_frame`: static TF in the launch file. Defaults are `z=1.3 m, pitch=3.14, yaw=3.14` (LiDAR mounted upside down). Edit [lidar_stick_localization.launch.py](lidar_stick_localization.launch.py) to match your mounting.

#### Parameters

The main parameters are in [lidar_stick_localization.yaml](lidar_stick_localization.yaml).

| Parameter | Value | Notes |
| --- | --- | --- |
| `registration_method` | `NDT_OMP` | `GICP_OMP` is also available |
| `ndt_resolution` | `1.0` | Lower to around `0.5` for better accuracy indoors |
| `voxel_leaf_size` | `0.2` | Downsampling of the input scan |
| `scan_min_range` / `scan_max_range` | `0.5` / `100.0` | Lower bound filters out points on your own body and hands |
| `use_imu` | `false` | Start with NDT only |
| `score_threshold` | `6.0` | Estimates with a worse score are rejected |

## Manual launch

You can also enter the container and start each component yourself instead of using the scripts.

```bash
xhost +local:root
docker compose up -d
docker compose exec livox bash

# Inside the container
ros2 launch livox_ros_driver2 msg_MID360_launch.py
ros2 run glim_ros glim_rosnode --ros-args -p config_path:=/root/config_glim
ros2 launch lidar_localization_ros2 lidar_stick_localization.launch.py
```

`compose.yaml` uses `restart: unless-stopped`, so stop it with `docker compose down` when you are done.

## Troubleshooting

- **No point cloud**: check the IPs in `config/MID360_config.json` and the host NIC's IP / subnet. Also make sure no firewall is blocking UDP ports 56100-56501.
- **GUI does not appear**: run `xhost +local:root` on the host and check that `echo $DISPLAY` is not empty.
- **GPU version does not start**: check that `docker run --rm --gpus all nvidia/cuda:12.2.0-base-ubuntu22.04 nvidia-smi` works. If it does not, use the CPU version (`cpu`).
- **Localization drifts or diverges**: check that the initial pose is correct and that the `base_link -> livox_frame` TF matches the actual mounting.

## License

[MIT License](LICENSE)
