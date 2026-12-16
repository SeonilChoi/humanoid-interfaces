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
