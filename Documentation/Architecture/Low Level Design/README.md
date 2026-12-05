# Low-level design

This folder records the April 2026 target specifications for MBB ya Kin. Use the [current architecture](../../../docs/architecture.md) and linked source files for today’s contracts. For example, the application now uses canonical international E.164 phone numbers. The original specifications describe earlier phone rules.

| Design document | What it records |
| --- | --- |
| [Module component design](1.%20Module%20Component%20Design.md) | Module responsibilities and interactions. |
| [Database design](2.%20Database%20Design.md) | Proposed PostgreSQL and Redis structures and integrity constraints. |
| [Detailed API specification](3.%20API%20Detailed%20Specification.md) | Planned endpoints, request and response schemas, and validation rules. |
| [Security design](4.%20Security%20Design.md) | Planned authentication, authorization, privacy, and infrastructure controls. |
| [Exception and error handling](5.%20Exception%20%26%20Error%20Handling.md) | Planned error contracts, retry behavior, logging, and monitoring. |

See the [high-level design index](../High%20Level%20Design/README.md) for the original architecture and the [project README](../../../README.md#validation) for scoped validation evidence.
