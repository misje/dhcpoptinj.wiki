## Help
Please refer to the [README](https://github.com/misje/dhcpoptinj/blob/dev/README.md) or the help output from the dhcpoptinj binary (`dhcpoptinj --help`).

## Practical use cases
_What do **you** use dhcpoptinj for?_

### Bridged OpenVPN Setup
* OpenVPN clients receive IP address from OpenVPN server in bridged tap configuration
* OpenVPN clients provide bridge interface to other devices
* Devices connected to client bridge receive IP address from primary DHCP server, but require a static route pushed for full connectivity
* dhcpoptinj used on OpenVPN clients to inject option to tell primary DHCP server to push static route only to these devices