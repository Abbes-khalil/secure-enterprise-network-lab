# Day 02 — Final Network Design

**Date:** 27/12/2026  
**Phase:** Network Design  
**Status:** Completed

## Objectives

Finalize the network architecture, define security policies and complete the IP addressing plan before starting implementation.

## Work Completed

- Created the Security & Traffic Flow Diagram.
- Defined authorized and restricted communications between VLANs.
- Completed the IPv4 addressing plan.
- Defined DHCP address ranges.
- Assigned static IP addresses to servers and network devices in the addressing plan.
- Defined management interfaces and default gateways.
- Finalized routing and security mechanisms.

## Technical Decisions

- Use /24 subnets for internal VLANs.
- Use /30 subnets for point-to-point routed links.
- Implement inter-VLAN routing using SVIs on the multilayer switch.
- Use OSPF Area 0 for internal dynamic routing.
- Deploy extended ACLs to control network traffic.
- Use NAT/PAT for external network connectivity.
- Restrict network device administration to authorized IT hosts.

## Deliverables

- `04-security-traffic-flow-diagram.drawio`
- `ip-addressing-plan.txt`

## Remaining Technical Checks

- Verify device and interface compatibility in Cisco Packet Tracer.
- Validate DHCP functionality and ACL response traffic during implementation.

## Next Steps

- Build the physical topology in Cisco Packet Tracer.
- Configure basic device settings.
- Configure VLANs and trunk links.
- Implement inter-VLAN routing.
- Test initial network connectivity.

## Conclusion

The network design phase is complete. The project is ready to move into the implementation phase.
