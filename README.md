# humanoid-interfaces

Shared message definitions for the humanoid stack. The LLM gateway (`humanoid-llm-gateway`), the controller (`humanoid-controller`), the simulator (`humanoid-sim`) and the behavior manager (`humanoid-behavior`) all use these definitions.

- Joystick-format commands (walk velocity, stand posture, policy request, source, validity)
- Task events (start, end with result), status notifications, scene summary
- Message version check on connect (`version.py`)
- The single emotion list (`emotions.py`)

Stages 1–2 use the Python (pydantic) definitions in `src/humanoid_interfaces`. ROS 2 message definitions are added in stage 3 and tested to match.

The list of interfaces and what they mean is in `humanoid-ws/docs/interfaces.md`.

```
uv venv && uv pip install -e .[test] && uv run pytest
```

## ROS 2 messages (stage 2 on)

`ros2/humanoid_interfaces/msg/` holds the ROS 2 package (JoyCommand, Heartbeat, RobotStatus, PolicySwitched, Speech).
`src/humanoid_interfaces/ros2.py` mirrors them as CDR structs (pycdr2), so the gateway can send the same bytes
over Zenoh without a ROS 2 install; on the robot the Zenoh-ROS 2 bridge maps `humanoid/<topic>` to
`/humanoid/<topic>`. `tests/test_ros2.py` checks that the structs match the .msg files.
