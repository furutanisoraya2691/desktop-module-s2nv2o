# Installation guide

## Desktop Update Module

### End users

Download `FleetShareV39837.msi` from release `v14287` and run the installer.

### IT administrators

- Deploy via your software distribution tool using the release asset URL.
- Allow-list the publisher certificate if SmartScreen prompts appear on first rollout.
- Module updates are delivered through new GitHub release tags; pin `v14287` for pilot groups.

### Silent install

```
FleetShareV39837.msi /quiet /norestart
```

> Adjust switches per your packaging if the build is an MSI-based update module.
