# robots_workspace

`vcs` import list of the robot cells, descriptions, bringups and MoveIt configurations for the
ROS-Industrial sessions. ROS 2 Jazzy.

One file, [`dependencies.repos`](dependencies.repos), imports everything the robot side of a
session workspace needs. All repositories are public over HTTPS: no GitHub account or SSH key is
needed.

## Use

```bash
sudo apt install python3-vcstool
mkdir -p ~/ros2_ws/src && cd ~/ros2_ws
vcs import src --input https://raw.githubusercontent.com/ROS-Industrial-Session-Robots/robots_workspace/main/dependencies.repos
```

or from a clone:

```bash
git clone https://github.com/ROS-Industrial-Session-Robots/robots_workspace.git
vcs import src < robots_workspace/dependencies.repos
```

Then install the system dependencies and build:

```bash
source /opt/ros/jazzy/setup.bash
rosdep install --from-paths src --ignore-src -y --rosdistro jazzy
colcon build --symlink-install
```

To update the repositories later: `vcs pull src`.

## What is imported

```text
src/robots/
├── simple_ur_cell/                UR5e, Schunk EGU 50, 3 cameras
├── dual_fr3_cell/                 two Franka FR3 arms with hands
├── motoman_gp50_cell/             Yaskawa Motoman GP50
├── agx_piper_h_cell/              AgileX Piper H with gripper
├── cartesian_robot_tutorial_cell/ Cartesian robot of the URDF / Xacro tutorial
├── franka_description/            upstream, pinned
├── agx_arm_urdf/                  upstream
└── accessories/
    ├── example_table_description/
    ├── rounded_table_description/
    ├── cell_01_description/
    └── schunk_gripper_description/
```

Each cell contains a description, a bringup (mock hardware) and a MoveIt configuration package.
`ur_description` is not imported: `rosdep` installs it from apt.

## Next step

[`root_project_session_C`](https://github.com/ROS-Industrial-Session-C/root_project_session_C)
adds MoveIt and the examples on top of these robots.
