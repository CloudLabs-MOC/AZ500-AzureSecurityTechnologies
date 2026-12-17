# Changelog 2026-12-11: Deploy Azure Kubernetes Cluster (masterdoc1)

Freshness refresh after Microsoft Ignite 2026, verified by a full live walkthrough in a CloudLabs lab instance (East US, Kubernetes 1.36.6 default).

## Ignite 2026 Book of News review

No Ignite 2026 announcement renames, retires or deprecates anything this lab uses (AKS portal create flow, Dsv3 VM sizes, Ubuntu node image, Cloud Shell, Az PowerShell `Import-AzAksCredential`, `kubectl`, Azure Load Balancer). The AKS items announced (Chaos Studio extension for AKS GA, Flex nodes for AKS, Foundry models and agents on AKS, Agent Sandbox extension, Kata CoCo confidential containers, Cobalt 200 VMs) are new optional features that the lab does not use, so no steps were added for them.

The changes below come from current portal behavior found during the walkthrough.

## Instructions/Labs/Deploy-Azure-Kubernetes-Cluster.md

| Step | Change | Why |
|---|---|---|
| Ex 1, step 2 | Added a Note and screenshot for the **Private Offers are now here** pop-up | Appears for every new lab user on the Marketplace page and covers the AKS tile |
| Ex 1, step 3 | Select the **Azure Kubernetes Service (AKS)** tile | Marketplace tiles no longer have a **Create** drop-down |
| Ex 1, step 4 (new) | Confirm **Plan** and select **Create** on the offer page | New offer page sits between the tile and the create wizard |
| Ex 1, step 5 | Fixed "Avaiable", "free" to `Free`, blade title casing; Availability zones now "Ensure it shows None" | Dev/Test preset sets zones to None automatically |
| Ex 1, step 8 | Removed "Update node pool" and the premature **Add (7)**; zones are cleared by unchecking Zone 1, 2, 3 | Blade is now **Add a node pool**; Add is not possible before a node size is chosen; zones list is now a checkbox list with no None option |
| Ex 1, step 12 | Now selects the **Monitoring** tab | Needed to reach the alert setting |
| Ex 1, step 13 (new) | Clear **Enable recommended alert rules**, then **Review + create** | Now selected by default; it adds Kubernetes end of support, NodeOS upgrade and cluster upgrade alert resources that the lab subscription policy denies (`RequestDisallowedByPolicy`), so validation failed |
| Ex 2 | Reworded Cloud Shell dialog steps to match **Welcome to Azure Cloud Shell**, **Getting started** (field is now **Storage account subscription**), **Mount storage account**, **Create storage account** | UI labels changed |
| Ex 2 | Fixed `<resouresegroupname>` placeholder typo | Typo |
| Ex 2 | Node verification note now expects one or two nodes | Autoscale (min 1, max 20) added a second node during the walkthrough |
| Ex 3 | Removed the Classic-mode confirmation step and the second `code` run; removed `a-sql-g7.png` | `code` now opens the editor directly |
| Ex 3 | Sample `kubectl apply` output now includes `configmap/rabbitmq-enabled-plugins created` | Matches real output |
| Ex 4 | Replaced broken `[kubectl get pods][kubectl-get]` reference links with inline code | Reference link targets were never defined |
| All | Descriptive alt text on every image | Accessibility and lint |

## Instructions/Labs/LabIntroV2.md

- "Architechture" to "Architecture"; "learn Azure Security Technologies" to "learn Azure Kubernetes Service" (shared by masterdoc1 and masterdoc2, both AKS labs).

## Screenshots

All live captures from the lab instance in Chrome (incognito) at 100% zoom, native 1.25x resolution, cropped to the step area, red box around only the element used, numbered badges matching the step's `(N)` markers, 2 px gray border, subscription name and signed-in account blurred. Replaced in place (same filenames): `cdn-nat-lab1-ex1-g1` to `g18`, `a-sql-g2` to `g6`, `create-aks-powershell-connect`. New: `cdn-nat-lab1-ex1-g2a`, `g3b`, `g12b`. Removed: `a-sql-g7`.

## Found but not changed

- `aks-output1.png` recaptured after the HTTP page loaded in the incognito window (store app is now titled "Contoso Pet Store").
- The manifest still uses `rabbitmq:3.10-management-alpine`; it works, but is older than the current AKS quickstart manifest.
- Platform side: no template or validation changes are needed. Alternatively, the lab policy could allow the alert rule resource types instead of the new Monitoring step.
