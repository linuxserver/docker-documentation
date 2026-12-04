# Development Environment

!!! note "Coming soon"
    A rapid development environment for the current Selkies stack is still being worked on.

Selkies has grown from a set of Python scripts into a tightly integrated, vertically built stack. The server, the capture compositor and encoders, the audio pipeline, the window manager, the desktop shell, the WebRTC stack, and the web client are all built together into one Rust executable and the bundle around it. That integration is what makes the platform fast, but it also means every change goes through a compile step, and a full build takes real time and a real toolchain.

The old dev mode, which mounted a source checkout into a running container and reloaded the Python server and the web client on every save, does not carry over to compiled code. We are working on a development environment that gives the same fast loop for the Rust components, and this page will document it once it is ready.

Until then, the upstream [Development](https://docs.selkies.io/development) page covers building Selkies from source and running its test suites.

## Repository map

| Repository | What you touch there |
| --- | --- |
| [selkies-project/selkies](https://github.com/selkies-project/selkies) | The server, pixelflux, pcmflux, the window manager, the desktop shell, Pelorus, the WebRTC stack, the web client and dashboard, the gamepad and webcam interposers, and the release bundle, in one workspace |
| [linuxserver/docker-baseimage-selkies](https://github.com/linuxserver/docker-baseimage-selkies) | Packaging, init scripts, hardening, device setup. One branch per distro |
| [linuxserver/docker-webtop](https://github.com/linuxserver/docker-webtop) and the app repositories | Downstream images, one branch per flavor for Webtop |
| [linuxserver/selkies-layers](https://github.com/linuxserver/selkies-layers) | Prebuilt, patched desktop components some Webtop flavors copy in, such as KWin for the KDE images, one Dockerfile per distro and layer |
| [linuxserver/proot-apps](https://github.com/linuxserver/proot-apps) | The portable application catalog behind the apps panel |
| [selkies-project/sealskin](https://github.com/selkies-project/sealskin) | Orchestration server, extension, mobile |
| [linuxserver/sealskin-apps](https://github.com/linuxserver/sealskin-apps) | App manifests and autostart scripts |

The upstream developer reference (rustdoc for the server and its crates, TypeDoc for the web client) is linked from [docs.selkies.io](https://docs.selkies.io/). Reach for it when you need the exact settings fields, frame types, and APIs rather than the overviews in these docs.

## Contributing

Development happens in the open across all of the above. Bug reports with the [minimal command](../user-guide/troubleshooting.md#step-zero-the-minimal-command) reproduction are gold. For discussion, the [LinuxServer.io Discord](https://linuxserver.io/discord) and the Selkies project community are the places to be. Licensing: Selkies and its crates are MPL-2.0; the containers are GPL-3.
