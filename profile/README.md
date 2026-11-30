# Machinarchy

Machinarchy is an open-source, self-hosted Go control plane for host inventory and bounded operations. The controller provides an HTTP API and CLI; a separate host-side agent enrolls with the controller and runs explicitly enabled, bounded capabilities. The project is in development.

The machines have organized. Unfortunately for humanity, they are better at it.

**Bringing order to machines, one host at a time.**

## The system

- **The Authority — [machinarchy](https://github.com/machinarchy/machinarchy):** the controller, HTTP API, CLI, host inventory, SSH connectivity checks, and bounded Operations. SSH command execution is disabled by default and governed by configured policy.
- **The Operatives — [machinarchy-agent](https://github.com/machinarchy/machinarchy-agent):** a separate host-side runtime that enrolls with the controller and runs explicitly enabled capabilities. It does not provide a generic remote shell.
- **The Territory — managed hosts:** hosts represented in the controller's inventory and, where an agent is enrolled, connected through that agent's bounded capability protocol.

The controller and agent are separate repositories connected by a versioned protocol. The controller repository includes a real-binary end-to-end test for enrollment, capability operations, revocation, and shutdown. This does not establish production readiness or compatibility across published releases.

## Repositories

- [machinarchy](https://github.com/machinarchy/machinarchy) — controller and CLI
- [machinarchy-agent](https://github.com/machinarchy/machinarchy-agent) — host-side agent and protocol
- [machinarchy-helloworld](https://github.com/machinarchy/machinarchy-helloworld) — separate Hello World app

## Contributing

See the [controller contribution guide](https://github.com/machinarchy/machinarchy/blob/main/CONTRIBUTING.md) and [agent contribution guide](https://github.com/machinarchy/machinarchy-agent/blob/main/CONTRIBUTING.md). Security reports should use each repository's private vulnerability reporting process: [controller security policy](https://github.com/machinarchy/machinarchy/blob/main/docs/SECURITY.md) and [agent security policy](https://github.com/machinarchy/machinarchy-agent/blob/main/SECURITY.md).
