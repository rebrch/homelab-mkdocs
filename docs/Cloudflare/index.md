# Cloudflare

Put Cloudflare to work for your homelab: manage DNS and keep records pointed at a changing home IP, publish services without opening ports using [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/), and lock them down with [Zero Trust Access](https://developers.cloudflare.com/cloudflare-one/policies/access/). Much of it works on the free plan.

!!! info
    As an employee of Cloudflare, these guides serve as my personal documentation on how to achieve specific goals in the Cloudflare environment.

!!! warning
    These guides will never be published with any Cloudflare protected IP or internal documentation of any kind. Any documentation found here is comprised from public documentation and will be noted as such, if applicable.

## Guides

- [Setting Up Dynamic DNS with `curl` requests](ddns-with-curl.md): keep a DNS record pointed at your home IP with a Bash script and the Cloudflare API.
