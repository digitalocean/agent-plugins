# Droplet MCP tool reference

Source of truth: `pkg/registry/droplet/` and `pkg/registry/common/region_tools.go`
in [digitalocean-labs/mcp-digitalocean](https://github.com/digitalocean-labs/mcp-digitalocean).
If this table and live `retrieve_schema` output differ, trust the live schema.

Tools are registered in the `droplets` service on `https://mcp.digitalocean.com/mcp`
(invoke as `droplets/<tool>`, e.g., `droplets/droplet-list`). Standalone
endpoint: `https://droplets.mcp.digitalocean.com/mcp` (bare tool names).

All arguments are PascalCase. `ID`, `DropletID`, `ActionID`, `ImageID`, and
`KernelID` are positive integers returned by read tools — never names.

Recommended `invoke_tool` output projections to keep context compact:
- `droplet-list`: `["droplets.id", "droplets.name", "droplets.status", "droplets.region.slug", "droplets.size_slug", "droplets.tags", "droplets.locked"]`
- `size-list`: `["sizes.slug", "sizes.available", "sizes.price_hourly", "sizes.price_monthly", "sizes.vcpus", "sizes.memory", "sizes.disk", "sizes.regions"]`
- `image-list`: `["images.id", "images.name", "images.slug", "images.type", "images.regions", "images.min_disk_size"]`

Risk column maps to `SKILL.md` tiers: **Read**, **Confirm**,
**Public exposure**, **Disruptive**, **Cost**, **Destructive**.

> Naming note: `reboot-droplet` and `droplet-enable-private-net` are the
> actual registered MCP tool names (older generated docs listed
> `droplet-reboot` and `enable-private-net-droplet`).

## Droplet lifecycle and inspection

| Tool | Arguments | Risk | Notes |
| --- | --- | --- | --- |
| `droplet-list` | `Page` (1), `PerPage` (50, max 200) | Read | Returns `droplets` summaries (`id`, `name`, `memory`, `vcpus`, `disk`, `region`, `image`, `size`, `size_slug`, `backup_ids`, `next_backup_window`, `snapshot_ids`, `features`, `locked`, `status`, `networks`, `created_at`, `kernel`, `tags`, `volume_ids`, `vpc_uuid`). Use `projection`. |
| `droplet-get` | `ID` (req) | Read | Full `droplet` object. Check `locked` before writes; poll after creates and actions. |
| `droplet-create` | `Name` (req), `Size` (req), `Region` (req), `ImageID` or `ImageSlug` (one req, mutually exclusive), `Backup` (false), `Monitoring` (false), `SSHKeys` (`string[]`), `Tags` (`string[]`) | Cost + Public exposure | Public IPv4 assigned by default (no VPC-only flag). Snapshots/custom images require `ImageID`. `SSHKeys` accepts numeric key IDs as strings or fingerprints; omitting it emails a temporary root password. Poll `droplet-get` until `status: "active"`. |
| `droplet-delete` | `ID` (req) | Destructive | Permanently destroys the Droplet, root disk, and automatic backups. Attached volumes, snapshots, Reserved IPs, and Load Balancers keep billing. Returns text; verify with `droplet-get`. |
| `droplet-action` | `DropletID` (req), `ActionID` (req) | Read | Returns `action` (`id`, `status`: `in-progress` / `completed` / `errored`, `type`, `started_at`, `completed_at`). |
| `droplet-backup-policy` | `ID` (req) | Read | Returns `backup_policy` schedule for the Droplet. |
| `droplet-kernels` | `ID` (req), `Page` (1), `PerPage` (100, max 200) | Read | Lists available `kernels` for legacy externally-managed-kernel Droplets. |
| `droplet-enable-private-net` | `ID` (req) | Confirm | Enables private networking on legacy Droplets. Returns `action`. |

## Single-Droplet actions

All single-Droplet actions return an `action` object to poll via `droplet-action`.

| Tool | Arguments | Risk | Notes |
| --- | --- | --- | --- |
| `reboot-droplet` | `ID` (req) | Disruptive | Graceful reboot. Preferred over `power-cycle-droplet`. |
| `power-cycle-droplet` | `ID` (req) | Disruptive | Hard reset (unplug equivalent); risk of filesystem corruption. |
| `power-on-droplet` | `ID` (req) | Confirm | Powers on an off Droplet. |
| `shutdown-droplet` | `ID` (req) | Disruptive | Graceful ACPI shutdown; billing continues while off. |
| `power-off-droplet` | `ID` (req) | Disruptive | Hard power off; risk of data corruption; billing continues while off. |
| `resize-droplet` | `ID` (req), `Size` (req), `ResizeDisk` (false) | Cost + Disruptive (+ Irreversible if `ResizeDisk: true`) | `ResizeDisk: false` changes CPU/RAM only (reversible). `ResizeDisk: true` permanently grows disk and prevents later downsizing to smaller-disk plans. GPU Droplets cannot be resized. Prefer `shutdown-droplet` first. |
| `rename-droplet` | `ID` (req), `Name` (req) | Confirm | Updates DigitalOcean name and PTR record; does not rename the Linux guest hostname. |
| `snapshot-droplet` | `ID` (req), `Name` (req) | Cost | Billable per GiB/month even after Droplet deletion. Shutting down first is recommended for consistency. |
| `restore-droplet` | `ID` (req), `ImageID` (req) | Destructive | Overwrites root disk from a backup/snapshot of this Droplet. Irreversible. |
| `rebuild-droplet` | `ID` (req), `ImageID` (req) | Destructive | Wipes root disk and reinstalls OS from `ImageID`. Irreversible. |
| `rebuild-droplet-by-slug` | `ID` (req), `ImageSlug` (req) | Destructive | Wipes root disk and reinstalls OS from `ImageSlug`. Irreversible. |
| `reset-droplet-password` | `ID` (req) | Confirm | Reboots Droplet and emails new root password to account email. Unsupported on OSes with internally managed passwords (AlmaLinux, Fedora, Rocky Linux). |
| `change-kernel-droplet` | `ID` (req), `KernelID` (req) | Confirm | Legacy externally-managed-kernel Droplets only; requires power cycle. |
| `enable-ipv6-droplet` | `ID` (req) | Public exposure | Assigns a public IPv6 address (unsupported on Private Droplets). |
| `enable-backups-droplet` | `ID` (req) | Cost | Enables recurring paid automated backups. |
| `disable-backups-droplet` | `ID` (req) | Confirm | Stops new automated backups. |

## Tag-based bulk Droplet actions

Each tool applies to **every Droplet with `Tag`** and returns an `actions`
array. Always paginate `droplet-list` and confirm every matching Droplet and
count before calling.

| Tool | Arguments | Risk | Notes |
| --- | --- | --- | --- |
| `power-on-droplets-tag` | `Tag` (req) | Confirm | Powers on all matching Droplets. |
| `shutdown-droplets-tag` | `Tag` (req) | Disruptive | Gracefully shuts down all matching Droplets (billing continues). |
| `power-off-droplets-tag` | `Tag` (req) | Disruptive | Hard powers off all matching Droplets (billing continues). |
| `power-cycle-droplets-tag` | `Tag` (req) | Disruptive | Hard power cycles all matching Droplets. |
| `enable-backups-droplets-tag` | `Tag` (req) | Cost | Enables paid backups on all matching Droplets. |
| `disable-backups-droplets-tag` | `Tag` (req) | Confirm | Disables backups on all matching Droplets. |
| `snapshot-droplets-tag` | `Tag` (req), `Name` (req) | Cost | Creates billable snapshots of all matching Droplets. |
| `enable-ipv6-droplets-tag` | `Tag` (req) | Public exposure | Assigns public IPv6 to all matching Droplets. |
| `enable-private-net-droplets-tag` | `Tag` (req) | Confirm | Enables private networking on all matching Droplets. |

## Images and image actions

| Tool | Arguments | Risk | Notes |
| --- | --- | --- | --- |
| `image-list` | `Page` (1), `PerPage` (50), `Type` (`"distribution"`, `"application"`, `"user"`, or omit) | Read | Returns `images` summaries (`id`, `name`, `slug`, `distribution`, `type`, `public`, `regions`, `created_at`, `min_disk_size`). |
| `image-get` | `ID` (req) | Read | Full `image` object including `status`, `size_gigabytes`, `min_disk_size`, `regions`. |
| `image-create` | `Name` (req), `Url` (req), `Region` (req), `Distribution`, `Description`, `Tags` (`string[]`) | Cost | Imports a custom Linux image (QCOW2, RAW, VHDX, VDI, VMDK) from `Url`. Billed per GiB/month. Poll `image-get` until `status: "available"`. |
| `image-update` | `ID` (req), `Name` (req) | Confirm | Renames a user image or snapshot. |
| `image-delete` | `ID` (req) | Destructive | Permanently deletes a user image or snapshot. Returns text; verify with `image-get`. |
| `image-action-transfer` | `ID` (req), `Region` (req) | Cost / Confirm | Copies an image/snapshot to another region. Poll with `image-action-get`. |
| `image-action-convert` | `ID` (req) | Cost + Irreversible | Converts a backup into a separately billed snapshot (cannot revert to backup). Poll with `image-action-get`. |
| `image-action-get` | `ImageID` (req), `ActionID` (req) | Read | Returns `action` status (`in-progress`, `completed`, `errored`). |

## Sizes and regions

| Tool | Arguments | Risk | Notes |
| --- | --- | --- | --- |
| `size-list` | `Page` (1), `PerPage` (50) | Read | Returns `sizes` with `slug`, `available`, `price_monthly`, `price_hourly`, `memory`, `vcpus`, `disk`, `transfer`, `regions`. Pass `PerPage: 200` and paginate to see all plans. |
| `region-list` | `Page` (1), `PerPage` (50) | Read | Common tool registered across services. Returns `regions` (`slug`, `name`, `available`, `features`, `sizes`). |
