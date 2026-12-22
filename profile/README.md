<p align="center">
  <a href="https://github.com/machinarchy/machinarchy"><img src="https://raw.githubusercontent.com/machinarchy/.github/main/assets/machinarchy-org-banner.png" alt="Machinarchy. Many machines. One control room. You decide. Rivet the robot stands at a console above a night city of server racks and looks back at you." width="100%"></a>
</p>

**Run commands across your Linux servers. See exactly what will happen, and who said yes.**

Machinarchy is a self-hosted control room for a fleet of hosts. It reaches them over SSH or through an agent, and you work in the browser, in the terminal or through the API.

- **You see it before it runs.** The hosts, the program and every argument are on screen first.
- **A second person can say yes.** Nobody approves their own request.
- **Every action is written down.** The audit trail is append-only.

[Install and start](https://github.com/machinarchy/machinarchy/blob/main/docs/user/install-and-start.md) · [Web UI](https://github.com/machinarchy/machinarchy/blob/main/docs/user/web-ui.md) · [CLI](https://github.com/machinarchy/machinarchy/blob/main/docs/user/commands.md) · [API](https://github.com/machinarchy/machinarchy/blob/main/docs/api/README.md) · [All documentation](https://github.com/machinarchy/machinarchy/blob/main/docs/README.md)

## The parts

| | Repository | What it does |
|---|---|---|
| <img src="https://raw.githubusercontent.com/machinarchy/.github/main/assets/machinarchy-controller.png" alt="" width="48"> | [**machinarchy**](https://github.com/machinarchy/machinarchy) | **The Gear.** The control plane: the server, the web UI, the CLI and the API. Start here. |
| <img src="https://raw.githubusercontent.com/machinarchy/.github/main/assets/machinarchy-agent.png" alt="" width="48"> | [**machinarchy-agent**](https://github.com/machinarchy/machinarchy-agent) | **The Crew.** A small program on a host, for machines you can't reach over SSH. It is not a remote shell. |
| <img src="https://raw.githubusercontent.com/machinarchy/.github/main/assets/machinarchy-helloworld.png" alt="" width="48"> | [machinarchy-helloworld](https://github.com/machinarchy/machinarchy-helloworld) | A separate Hello World app. |

## Good to know

Machinarchy is in development (0.x), and a release may change behaviour: read the [upgrade notes](https://github.com/machinarchy/machinarchy/blob/main/docs/operator/upgrade-notes.md) and [what it can't do yet](https://github.com/machinarchy/machinarchy#what-it-cant-do-yet).

Want to help? Start with the [contribution guide](https://github.com/machinarchy/machinarchy/blob/main/CONTRIBUTING.md). Found a security problem? Report it in private, as the [security policy](https://github.com/machinarchy/machinarchy/blob/main/.github/SECURITY.md) says.

*The machines have organized. They still ask first.*
