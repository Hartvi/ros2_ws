## basic building
```bash
~/ros2_ws$ rosdep install -i --from-path src --rosdistro jazzy -y
~/ros2_ws$ colcon build --packages-select cpp_pubsub

### T1
~/ros2_ws$ source install/setup.bash
~/ros2_ws$ ros2 run cpp_pubsub talker

### T2
~/ros2_ws$ source install/setup.bash
~/ros2_ws$ ros2 run cpp_pubsub listener
```

```bash
### interfaces

~/ros2_ws/src$ ros2 pkg create --build-type ament_cmake --license Apache-2.0 tutorial_interfaces
cd tutorial_interfaces
~/ros2_ws/src/tutorial_interfaces$ mkdir msg srv
~/ros2_ws/src/tutorial_interfaces$ echo "int64 num" > msg/Num.msg

colcon build --packages-select tutorial_interfaces
source install/setup.bash
ros2 interface show tutorial_interfaces/msg/Num
ros2 interface show tutorial_interfaces/msg/Sphere
ros2 interface show tutorial_interfaces/srv/AddThreeInts
```

## build message in the same package:
```bash
~/ros2_ws$ colcon build --packages-up-to more_interfaces
```

## cpp parameters
Run with **dependencies**:
```bash
ros2 pkg create --build-type ament_cmake --license Apache-2.0 cpp_parameters --dependencies rclcpp

# check for dependencies in ws root:
rosdep install -i --from-path src --rosdistro jazzy -y

# run node then view parameter:
ros2 param describe /minimal_param_node my_parameter

ros2 param list
# set param
ros2 param set /minimal_param_node my_parameter earth
```

### ros2 doctor
```bash
ros2 doctor
```


### add plugins
```bash
ros2 pkg create --build-type ament_cmake --license Apache-2.0 --dependencies pluginlib --node-name area_node polygon_base

# use plugin:
ros2 pkg create --build-type ament_cmake --license Apache-2.0 --dependencies polygon_base pluginlib --library-name polygon_plugins polygon_plugins

colcon build --packages-select polygon_base polygon_plugins
```