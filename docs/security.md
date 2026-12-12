# Security Model — a4r0n-host

## Threats

- Container escape
- Noisy neighbor / resource exhaustion
- Credential theft
- Unauthorized access to runtimes
- Lateral movement between agents

## Controls

- Minimal base images, no unnecessary packages
- Dropped capabilities, seccomp, AppArmor/SELinux
- Network segmentation and policies
- Short-lived credentials via secrets manager
- Runtime integrity monitoring
- Comprehensive audit and access logs
- Resource quotas and limits
