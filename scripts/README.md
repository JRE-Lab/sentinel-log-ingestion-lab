# Scripts

These helper scripts automate common lab tasks.

The provisioning script will install the `sentinel` Azure CLI extension if it is missing.

## Provision the workspace

```bash
./scripts/provision-workspace.sh
```

Optional environment variables:

- `LOCATION` (default: `eastus`)
- `RESOURCE_GROUP` (default: `rg-sentinel-lab`)
- `WORKSPACE_NAME` (default: `law-sentinel-lab-$RANDOM`)
- `SUBSCRIPTION_ID` (optional)

## Generate activity logs

```bash
./scripts/generate-activity.sh
```

## Cleanup

```bash
./scripts/cleanup.sh
```
