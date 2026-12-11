# humanoid-interfaces

Shared message definitions for the humanoid stack. The LLM gateway (`humanoid-llm-gateway`), the controller (`humanoid-controller`), the simulator (`humanoid-sim`) and, later, the behavior manager all use these definitions.

- Joystick-format commands (walk velocity, stand posture, policy switch)
- Task events (start, end with result), status notifications
- Message version check on connect

The list of interfaces and what they mean is in `humanoid-ws/docs/interfaces.md`.
