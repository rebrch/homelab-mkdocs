# Welcome to Homelab Guides

This site is a Homelab community collaboration effort to bring useful guides and resources into one central place.
We are not the source of truth on any topic. However, the guides here can be used as functional documentation for those who don't wish to spend an eternity in official product documentation or terrible YouTube videos.

New here? Start with:

- [Community Info](community/community_info.md): who we are and where to find us.
- [Zoey's Homelab Culture Guide](community/culture_guide.md): how the community works and what to expect.

## Topics

- **[Automation & Orchestration](Automation/Docker/compose.md)**: Streamline your homelab with automation and orchestration tools like Ansible, Docker Compose and Terraform: simplify repetitive tasks, manage configuration, and deploy infrastructure as code.

- **[Cloudflare](Cloudflare/ddns-with-curl.md)**: Put Cloudflare to work for your homelab: manage DNS and keep records pointed at a changing home IP, publish services without opening ports using [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/), and lock them down with [Zero Trust Access](https://developers.cloudflare.com/cloudflare-one/policies/access/). Much of it works on the free plan.

    ??? info "About the Cloudflare guides"
        Any guides published by Cloudflare employees will be noted, and serve as personal documentation on how to achieve specific goals in the Cloudflare environment.

        These guides will never be published with any Cloudflare protected IP or internal documentation of any kind. Any documentation found here is comprised from public documentation and will be linked.

- **[Hardware](Hardware/Memory/dimm-types.md)**: Discover the essential components for your homelab: servers, networking equipment, storage devices, and power management. These guides help you select and set up the right hardware for your needs.

- **Monitoring** *(coming soon)*: Gain insight into the health and performance of your homelab. Explore metrics, logs, alerting and dashboards with tools like [Prometheus](https://prometheus.io) and [Grafana](https://grafana.com).

- **Networking** *(coming soon)*: Master network design, configuration, and security within your homelab. Whether you're setting up VLANs or VPNs, or learning routing and switching, these guides help you build a robust and secure network.

- **[Projects](Projects/car_thing.md)**: Hands-on homelab projects: repurposing hardware, building gadgets, and other things the community has made.

- **Security** *(coming soon)*: Safeguard your homelab against threats. Explore firewalls, intrusion detection and prevention systems (IDS/IPS), and security best practices.

- **Storage** *(coming soon)*: Understand storage technologies, including Network-Attached Storage (NAS), Storage Area Networks (SAN), and software-defined storage. Learn how to configure RAID, set up shared storage, and keep your data redundant and protected.

- **Virtualization** *(coming soon)*: Dive into virtual machines (VMs) and containers. Learn how to set up hypervisors such as [Proxmox VE](https://proxmox.com), VMware ESXi or Microsoft Hyper-V, and container platforms like [Docker](https://docker.com) and [Kubernetes](https://kubernetes.io).

!!! note
    **Everything on this site is contributed content.** As such, everything can be edited, but will be subject to review.  
    The source is on GitHub at [HomelabCommunity/guides-mkdocs](https://github.com/HomelabCommunity/guides-mkdocs). To help out, see the [Contribution Guide](community/contributing.md).  
    The site itself is proudly hosted on Cloudflare Pages.
