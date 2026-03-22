# Firewall Backends (nft vs legacy)

This image ships **both** `iptables` (nft-backed) and `iptables-legacy` (xtables). At runtime, the entrypoint automatically selects a working backend.

## Selection Logic

| Kernel version | Preferred backend | Fallback |
|---------------|-------------------|----------|
| ≥ 4.18 (new) | **nft** (`iptables`) | legacy (`iptables-legacy`) |
| < 4.18 (old, e.g. 4.4) | **legacy** (`iptables-legacy`) | nft (`iptables`) |

## How It Works

1. The entrypoint detects the kernel version
2. It attempts to toggle a chain policy (`DROP` ↔ `ACCEPT`) on `OUTPUT` using the preferred backend
3. If the toggle succeeds, that backend is selected
4. If it fails, the fallback backend is tested the same way
5. If legacy is selected and nft tables already contain rules in the network namespace, the entrypoint flushes nft tables **once** to avoid mixed stacks

The selected backends are exported as `IPT` (IPv4) and `IP6T` (IPv6) to `/run/xt/backend.env`, which all other scripts source.

## Log Output

On newer kernels:
```
[ENTRYPOINT] Kernel: 6.8.0-xx
[ENTRYPOINT] Using IPv4 backend: iptables
```

On older systems:
```
[ENTRYPOINT] Kernel: 4.4.0-xxx
[ENTRYPOINT] Using IPv4 backend: iptables-legacy
```

## Why This Matters

- Some hosts (especially older NAS devices, VMs, or WSL) don't support nftables properly
- Docker Desktop on macOS/Windows uses a Linux VM whose kernel may behave differently
- Mixing nft and legacy rules in the same namespace causes unpredictable behavior — the entrypoint prevents this

No manual configuration is needed. The container handles backend selection automatically.
