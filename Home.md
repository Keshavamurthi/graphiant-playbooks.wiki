# # Graphiant Backbone Configuration Support

  Native Ansible support for managing Graphiant Backbone (Core) devices is now available via the graphiant_backbone module. This framework standardizes Core device management with existing Edge
  workflows, ensuring a consistent user experience.

## ##   Key Features

   * Automated Orchestration: Automatically handles prerequisites, such as creating sites (gsdk.create_site) and phasing physical underlays, before applying final configurations.
   * Idempotent Deconfiguration: Performs live state checks (gsdk.get_device_info) to safely reset interfaces without producing errors on repeated runs.
   * Single Source of Truth: Manage links, IPsec tunnels, WAN circuits, and syslog targets within a single, structured YAML file.
   * SDK-First Implementation: Standardized on Graphiant SDK methods, removing generic API/HTTP terminology for better maintainability.

## ##   Supported Operations

   * ****configure****: Performs a full Backbone configuration push (Name, Region, Site, Interfaces, and VRFs).
   * ****deconfigure****: Executes an orchestrated full teardown of all backbone settings in the correct dependency order.
   * ****configure_site_info****: Targeted update of the device-level name, regionName, and site block.
   * ****configure_core_to_core_interfaces****: Configures loopbacks, core-to-core links, and disabled ports.
   * ****deconfigure_core_to_core_interfaces****: Resets core-to-core interfaces to the enterprise default LAN.
   * ****configure_core_to_core_tunnel_interfaces****: Configures core_to_core_ipsec_tunnel interfaces.
   * ****deconfigure_core_to_core_tunnel_interfaces****: Deletes core-to-core IPsec tunnel interfaces.
   * ****configure_wan_circuits****: Configures ISP transit interfaces (isp-*) and their paired P2MP tunnels.
   * ****deconfigure_wan_circuits****: Resets ISP transit interfaces to the default LAN.
   * ****configure_direct_peer_interfaces****: Configures direct-peer circuit interfaces (direct-peer-*).
   * ****deconfigure_direct_peer_interfaces****: Resets direct-peer interfaces to the default LAN.
   * ****configure_syslog_targets****: Configures per-VRF syslog collection targets.
   * ****deconfigure_syslog_targets****: Removes per-VRF syslog targets by resetting them to null.

## ##   Quick Example

Refer ansible_collections/graphiant/naas/playbooks/backbone_management.yml for the sample Playbook,
````
    - name: Push full Core (backbone) configuration
      graphiant.naas.graphiant_backbone:
        host: "https://api.graphiant.com"
        username: "{{ graphiant_username }}"
        password: "{{ graphiant_password  }}"
        interface_config_file: ""sample_backbone_config.yaml"
        operation: "configure"
        detailed_logs: true
        state: present
````

  For detailed technical references, see ansible-doc graphiant.naas.graphiant_backbone.
