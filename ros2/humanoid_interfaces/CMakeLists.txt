cmake_minimum_required(VERSION 3.8)
project(humanoid_interfaces)
find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)
rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/JoyCommand.msg"
  "msg/Heartbeat.msg"
  "msg/RobotStatus.msg"
  "msg/PolicySwitched.msg"
  "msg/Speech.msg"
)
ament_package()
