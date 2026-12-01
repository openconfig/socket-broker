# socket-broker - Socket Broker for Network Namespaces

socket-broker is a Go library for Linux that opens a socket inside a given
network namespace and hands the open socket to another process over a Unix
domain socket.

Network devices often run applications in containers. An application may need
a socket in a network namespace (for example, one that holds a VRF) that it
cannot enter itself, because entering a namespace needs elevated privileges.
With socket-broker, a small privileged broker opens the socket in the right
namespace and passes it to the application. The application then uses it like
any other socket.

Supported socket types:

*   TCP and UDP (IPv4 and IPv6), as client or listening sockets.
*   Raw packet sockets (`AF_PACKET`), bound to an interface.

## Status

This project is under active development. The first release contains the Go
library. A reference broker service and client will follow.

The API should be considered unstable, and breaking changes may be introduced.

## Requirements

*   Linux.
*   The broker needs permission to enter network namespaces (`CAP_SYS_ADMIN`)
    and to open raw sockets (`CAP_NET_RAW`). Applications that receive sockets
    need no extra privileges.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Apache 2.0. See [LICENSE](LICENSE).

## Disclaimer

This is not an officially supported Google product. Eligibility for the
[Google Open Source Software Vulnerability Rewards Program](https://bughunters.google.com/open-source-security)
is determined by the
[Google Open Source Software Vulnerability Reward Program Rules](https://bughunters.google.com/about/rules/open-source/google-open-source-software-vulnerability-reward-program-rules).
