# Changelog 2026-12-11: Configure and Secure ACR & AKS (masterdoc2)

File: `Instructions/Labs/guidedlab_LAB_09_ConfiguringandSecuringACRandAKS.md` (copied from `lab-wise-modules` into `guided-labs` with its images).

This is a freshness refresh after Microsoft Ignite 2026. It was checked by running the whole lab live in a CloudLabs instance: East US cluster, Kubernetes 1.36.6, Chrome incognito.

## Ignite 2026 Book of News review

No Ignite 2026 announcement renames, retires or deprecates anything this lab uses. The lab uses:
- ACR Basic, `az acr create`, `az acr build`
- The AKS portal create flow with the Dev/Test preset and Azure CNI Node Subnet
- `az aks update --attach-acr`, `az role assignment create`
- Cloud Shell, `kubectl`, and Azure Load Balancer (public and internal)

The AKS items Microsoft announced are new optional features that the lab does not use, so no steps were added for them:
- Chaos Studio extension for AKS (GA)
- Flex nodes for AKS
- Foundry models and agents on AKS
- Agent Sandbox extension
- Kata CoCo confidential containers
- Cobalt 200 VMs

The changes below come from current portal behaviour found during the walkthrough. No steps were removed.

## Step changes

| Task / step | Change | Why |
|---|---|---|
| Task 1, Getting started | "Subscription (2)" is now "Storage account subscription (2)" | The field was renamed when **Mount storage account** is selected |
| Task 3, step 2 | "Clusters page" is now "Kubernetes center \| Clusters page" | Searching Kubernetes services now opens **Kubernetes center** |
| Task 3, Basics table | Availability zones: "None (set automatically by the Dev/Test preset)" | The preset sets it and the field is read-only |
| Task 3, step 4 | "Next: Node Pools >" is now "Next" | The button label changed |
| Task 3, Node pools | Added "scroll down" | **Node auto provisioning** now sits above **Enable virtual nodes** |
| Task 3, Networking | "click Create (3)" is now "click Next (3)" | Wrong text: the screenshot and the flow use **Next** |
| Task 3, Integrations | Now names the **Integrations** tab and says to leave the defaults | **Next** from Networking lands on Integrations, not Monitoring |
| Task 3, Monitoring | "Uncheck" is now "ensure it is cleared", plus a Note | **Enable Container Logs** is cleared by default in Dev/Test |
| Task 3, Resource groups search | "press Enter" is now "select Resource groups (2) under Services", with a new screenshot (`g37`) | Pressing Enter in portal search no longer opens the result |
| Task 3, MC_ resource group | Added a screenshot (`g38`) | The step had no image |
| Task 3, nodes Note | Now expects at least two **Ready** nodes | The Dev/Test node pool autoscales from 2 to 5 nodes |
| Task 5, step 1 | Added (1) and (2) markers | They match the screenshot badges |
| Task 5, `code` Note | Removed the "Switch to Classic Cloud Shell" instruction and `Bash6.png` | `code` now opens the editor directly and no pop-up appears |
| Task 7, internal IP | "It will be Pending, use CLUSTER-IP" is now "if `<pending>`, wait about a minute and run again" | A private IP from the subnet was assigned within about 30 seconds |

## Screenshots

Every screenshot was taken live in Chrome incognito at 100% zoom and native 1.25x resolution. Wide terminal lines were captured in halves and stitched together so they did not have to be shrunk.

Annotation:
- Red boxes go around only the element each step uses.
- Numbered badges sit on the top-right corner, or on the right edge for menu items, and match the step's (N) markers.
- Every screenshot has a 2 px gray border.
- Blurred: subscription names and IDs, the tenant name and domain, and the deployment ID.

Files:
- **Replaced (same names):** `cdn-nat-lab2-e21-g1` to `g4`, `g6` to `g31`, `g33` to `g36`, `Bash4`, `lab9-4-1`, `internal`, `nginx`, `Labs/kubeimg2`
- **New:** `cdn-nat-lab2-e21-g37`, `cdn-nat-lab2-e21-g38`
- **Removed:** `Bash6`

## Found but not changed

- **Monitoring defaults.** The Dev/Test preset now turns on Managed Prometheus and the recommended alert rules. The cluster resource group ends up with about 20 alert and Prometheus resources, plus an `MA_..._managed` resource group. The lab works with them. If a CloudLabs policy restricts resource types (as in deployment 2513471, where the policy was also broken), these resources need to be allowed.
- **Lost variables after a Cloud Shell reconnect.** Cloud Shell disconnected during the long `az aks update --attach-acr`. After reconnecting, `$ACRNAME` and the Task 4 variables are empty, so Task 5's `echo $ACRNAME` prints nothing. A learner who reconnects must re-run the `ACRNAME=...` line.
- **Wrong lab file path.** Task 5 step 2 still mixes `AZ500-AzureSecurityTechnologies-lab-files` and `...-prod` in the path.
- **Leftover placeholders.** Task 4 step 3 still uses the `<contosotradersacr$deploymentid>` placeholder wording.
- **Getting-started page.** `getting-started-m2.md` still says "Architechture" and "learn Azure Security Technologies".
- **masterdoc2.json pointers.** The live `masterdoc2.json` (`lab-wise-modules`) points at `lab-wise-modules/.../guidedlab_LAB_09...md`. Repoint it to `guided-labs` once this branch is merged upstream.

## Follow-up fixes (same day)

- **Task 4, step 3:** replaced the leftover `<$RESOURCE_GROUP_NAME>`, `<$subscriptionId>` and `<contosotradersacr$deploymentid>` placeholders with `$RG_AKS`, `<SUBSCRIPTION_ID>` and `<ACR_NAME>`. The Note now says which two values to replace and injects the subscription ID.
- **Task 5, step 2:** both YAML files now use one path, `C:\AllFiles\AZ500-AzureSecurityTechnologies-lab-files\Allfiles\Labs\09\`. The VM template must place both files there.
- **Task 5, `echo $ACRNAME`:** added a Note telling learners to re-run the `ACRNAME=...` line if the output is empty after a Cloud Shell reconnect.
- **`getting-started-m2.md`:**
  - Fixed "Architechture" and "learn Azure Security Technologies".
  - The tab is called **Environment**, not "Environment Details".
  - The split-window step now uses the new **Layout** menu → **Guide in a new window**.
  - Resources step now has (1) and (2) markers.
  - New screenshots `acraks-gs_env`, `acraks-gs_layout`, `acraks-gs_res`, `acraks-gs_zoom` and `acraks-gs_next`. They use new names so the shared images in `LabIntroV2.md` stay untouched.
- **Not retaken:** `SSG`, `Getting` and `m36-gt-lab-gs-g8` to `g10`, because the lab VM's web console didn't display properly during this session.
- **`masterdoc2.json`:** repointed on `lab-wise-modules` in a separate pull request.
