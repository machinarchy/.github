<p align="center">
  <a href="https://github.com/machinarchy/machinarchy"><img src="https://raw.githubusercontent.com/machinarchy/.github/main/assets/machinarchy-org-banner.png" alt="Machinarchy. Many machines. One control room. You decide. Rivet the robot stands at a console above a night city of server racks and looks back at you." width="100%"></a>
</p>

**Change control for your Linux servers. See exactly what will happen, and who said yes.**

Machinarchy is a self-hosted gate in front of your servers. Run a command, or describe how your hosts should look: either way you see the change first, it can wait for a second person, and everything is written down. You work in the browser, in the terminal or through the API.

**[Try it in your browser](https://machinarchy.github.io/machinarchy/demo/)** · [Website](https://machinarchy.github.io/machinarchy/) · [Install and start](https://github.com/machinarchy/machinarchy/blob/main/docs/user/install-and-start.md) · [Documentation](https://github.com/machinarchy/machinarchy/blob/main/docs/README.md)

<a href="https://machinarchy.github.io/machinarchy/demo/"><picture>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/machinarchy/.github/main/assets/machinarchy-demo-light.png">
  <img src="https://raw.githubusercontent.com/machinarchy/.github/main/assets/machinarchy-demo-dark.png" alt="Two screens of the demo. olena asked to restart nginx on three servers, and her page says that it waits for another person. maria sees the same command on her phone, with the buttons Approve run and Reject." width="100%">
</picture></a>

The demo has made-up servers and nothing to install: ask for a change and say yes to it, or find out why a server stopped answering.

- **You see it before it runs.** The hosts, the program and every argument are on screen first.
- **A second person can say yes.** Nobody approves their own request.
- **Every action is written down.** The audit trail is append-only.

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
