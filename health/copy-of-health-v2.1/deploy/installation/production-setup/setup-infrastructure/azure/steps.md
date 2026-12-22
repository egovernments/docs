# Steps

## Overview

### Steps at a glance

**Part 1: Prepare Azure**

<table><thead><tr><th width="62.41015625">#</th><th>Step</th><th>Where</th></tr></thead><tbody><tr><td>1</td><td>Create a Service Principal</td><td>Azure</td></tr><tr><td>2</td><td>Create the Filestore Storage Account</td><td>Terminal (Azure CLI)</td></tr></tbody></table>

**Part 2: Prepare GitHub**

<table><thead><tr><th width="74.58984375">#</th><th>Step</th><th width="342.41015625">Where</th></tr></thead><tbody><tr><td>3</td><td>Fork GitHub Repositories</td><td>GitHub</td></tr><tr><td>4</td><td>Add Azure Keys to GitHub Repository</td><td>GitHub</td></tr><tr><td>5</td><td>Enable GitHub Actions</td><td>GitHub</td></tr></tbody></table>

**Part 3: Edit the configuration**

<table><thead><tr><th width="61.7734375">#</th><th>Step</th><th>Where</th></tr></thead><tbody><tr><td>6</td><td>Modify Configuration Files</td><td>Editor / terminal</td></tr><tr><td>7</td><td>Configure Infrastructure-as-code</td><td>Editor</td></tr><tr><td>8</td><td>Generate SSH Key Pair</td><td>Terminal + GitHub</td></tr></tbody></table>

**Part 4: Install**

<table><thead><tr><th width="50.33984375">#</th><th>Step</th><th>Where</th></tr></thead><tbody><tr><td>9</td><td>Trigger Installation</td><td>Terminal + GitHub Actions</td></tr></tbody></table>

**Part 5: After Install**

<table><thead><tr><th width="61.08203125">#</th><th>Step</th><th>Where</th></tr></thead><tbody><tr><td>10</td><td>Configure Domain Name</td><td>Terminal + DNS provider</td></tr><tr><td>11</td><td>Create Service Secrets</td><td>Terminal (kubectl)</td></tr></tbody></table>

{% hint style="info" %}
**Tip -** Steps 6, 7 and 8 all change files in your fork. Make all three, then push once in step 9: every push to the install branch starts a new install run.
{% endhint %}

### Get help from Claude Code (optional)

The hcm-install skill for Claude Code walks you through this guide, checks your fork before you push and explains failed runs. It covers the same steps as this page; you can follow the page on its own.

##### Set it up

1. Install [Claude Code](https://claude.com/claude-code).
2. Download `hcm-install-skill.zip` (from \<where-your-team-shares-the-skill>) and unzip it into your Claude Code skills folder:

```
unzip hcm-install-skill.zip -d ~/.claude/skills/
ls ~/.claude/skills/hcm-install
```

{% file src="../../../../../.gitbook/assets/hcm-install-skill.zip" %}

You should see `SKILL.md`, `references/` (`azure.md`, `aws.md`, `troubleshooting.md`) and `scripts/` (`preflight.py`, `diagnose_run.py`). To update the skill later, unzip the new version over it. Claude Code picks it up in the next session.

3. Start Claude Code in your local clone of `health-campaign-devops` and describe what you are doing, e.g. _"I'm installing HCM on Azure, and I'm on step 6"_. Claude loads the skill on its own; you can also ask for it by name.

##### What it does

<table><thead><tr><th width="171.46875">When</th><th>What the skill does</th></tr></thead><tbody><tr><td>Any step</td><td>Explains the steps for Azure or AWS and points out the mistakes that most often break installs: the DB password rules, all 8 git-sync lines, the right <code>egov-demo-azure*.yaml</code> files, leftover example values in <code>input.yaml</code>, and on AWS: keeping AWS keys out of the repository (GitHub push protection, AWS key quarantine) and the filestore bucket.</td></tr><tr><td>Before you push (step 9)</td><td>Runs a pre-flight check on your clone and lists each problem as PASS, WARN or FAIL. It can fix pure file edits (git-sync lines, a workflow path, key indentation) after you agree.</td></tr><tr><td>A run fails</td><td>Reads the failed job and step of the run and matches it to a cause and a fix.</td></tr><tr><td>After the install</td><td>Helps with the domain, the service secrets, loading the seed data and pods that do not start (steps 10 and 11). It connects kubectl to the new cluster with a separate kubeconfig, so your other clusters are not touched, and restarts pods a few at a time to stay under the Docker Hub pull limit.</td></tr></tbody></table>

You can also run the two scripts yourself:

```
python3 ~/.claude/skills/hcm-install/scripts/preflight.py --repo <path-to-your-clone> --cloud azure
python3 ~/.claude/skills/hcm-install/scripts/diagnose_run.py --repo <your-github-account>/health-campaign-devops [--run <run-id>]
```

{% hint style="info" %}
**Keep secrets out of the chat**

Never paste a client secret, storage key, DB password or private key into Claude. Type them into GitHub's secrets page or your own terminal; the skill gives you commands that keep them off the screen (`read -s`, `| pbcopy`). The pre-flight check never prints key material or secret values.
{% endhint %}

{% hint style="info" %}
**Claude asks before it pushes**

A push to `release-githubactions-azure` starts a real install that costs money. The skill tells you to make all edits and push once, and Claude asks before pushing anything itself. You remain responsible for what is pushed and created.
{% endhint %}

## Steps

{% stepper %}
{% step %}
### Create a Service Principal

Azure portal or CLI

* Create a service principal in your Azure account.
* Assign it these roles on the subscription (or on the resource group you will use):
  * Contributor
  * User Access Administrator: Terraform needs this to give the AKS identity the Network Contributor role on the VNet and subnet, so AKS can create load balancers.
* Note its client ID, client secret, tenant ID and subscription ID.

{% hint style="info" %}
**Done when:** You have the client ID, client secret, tenant ID and subscription ID, and the service principal has Contributor and User Access Administrator.
{% endhint %}
{% endstep %}

{% step %}
### Create the Filestore Storage Account

What it is for: DIGIT's `egov-filestore` service stores every file the system handles in Azure Blob Storage: Excel templates uploaded in the HCM Console (boundaries, facilities, users, targets), generated campaign and credential sheets, PDFs from pdf-service, and photos and signatures from the field app. Terraform creates the cluster, database and network, but not this storage account. Without it, uploads fail, and campaign creation in the Console stops at the file upload or template generation step.

You need:

* A StorageV2 storage account.
* A private container in it whose name matches `egov-filestore.fixed-bucketname` in `health-campaign-devops/config-as-code/environments/egov-demo-azure.yaml` (default: `egov-filestore`).
* The storage account name and one of its access keys, for the `AZURE_FILESTORE_ACCOUNT_NAME` and `AZURE_FILESTORE_ACCOUNT_KEY` secrets in the next step.

Create it with the Azure CLI as the service principal (below). You can also use the Azure portal, but only if your own user account has a role on the subscription; if the portal shows no subscriptions or "Error fetching data", use the CLI.

1\. Install the Azure CLI (one time). Check with `az version`; if it is not found:

```
brew install azure-cli
```

On Windows or Linux, see Microsoft's "Install the Azure CLI" page.

2\. Load the service principal values without saving them in shell history (zsh syntax; `-s` hides the secret as you paste it):

```
read "AZ_CLIENT_ID?Client ID: "
read "AZ_TENANT_ID?Tenant ID: "
read -s "AZ_CLIENT_SECRET?Client secret: "; echo
read "AZ_SUB_ID?Subscription ID: "
```

In bash, use `read -p "Client ID: " AZ_CLIENT_ID` and `read -s -p "Client secret: " AZ_CLIENT_SECRET` instead.

3\. Sign in as the service principal and select the subscription:

```
az login --service-principal -u "$AZ_CLIENT_ID" --tenant "$AZ_TENANT_ID" -p "$AZ_CLIENT_SECRET"
az account set --subscription "$AZ_SUB_ID"
az account show -o table
```

The output should show your subscription with `State: Enabled`.

4\. Choose names:

```
RG=hcm-filestore-rg
LOC=centralindia
SA=hcmdemofilestore01
az storage account check-name -n $SA -o table
```

* `LOC` must match `location` in `input.yaml`. List regions with `az account list-locations -o table`.
* `SA` must be 3–24 lowercase letters and numbers and unique across all of Azure. If `NameAvailable` is `False`, pick another name.
* A separate resource group keeps the storage account apart from the one Terraform uses for the cluster.

5\. Create the resource group, storage account and container:

```
az provider register --namespace Microsoft.Storage --wait
az group create -n $RG -l $LOC -o table
az storage account create -g $RG -n $SA -l $LOC --sku Standard_LRS --kind StorageV2 \
  --min-tls-version TLS1_2 --allow-blob-public-access false -o table

az storage container-rm create --storage-account $SA -g $RG -n egov-filestore --public-access off -o table
```

The last command should print a row for `egov-filestore`. The `container-rm` commands go through the Azure management API, so they don't need the account key and avoid an XML-parsing error that the `az storage container` commands hit on some Mac Homebrew installs (`No module named expat`).

6\. Check it:

```
az storage container-rm list --storage-account $SA -g $RG --query "[].{name:name, public:publicAccess}" -o table
```

You should see `egov-filestore` with public access empty or `None` (private).

7\. Copy the values for the GitHub secrets (next step). The first command prints the account name, for `AZURE_FILESTORE_ACCOUNT_NAME`. The second copies the account key to the clipboard without showing it, for `AZURE_FILESTORE_ACCOUNT_KEY`; paste it into GitHub straight away.

```
echo $SA
az storage account keys list -g $RG -n $SA --query "[0].value" -o tsv | tr -d '\n' | pbcopy
```

8\. Clean up the terminal:

```
unset AZ_CLIENT_SECRET
az logout
```

<details>

<summary><strong>Troubleshooting</strong></summary>

<table><thead><tr><th width="207.453125">Error</th><th>Meaning</th></tr></thead><tbody><tr><td><code>AADSTS7000215: Invalid client secret</code></td><td>The secret is wrong or expired. Create a new one.</td></tr><tr><td><code>AuthorizationFailed</code></td><td>The service principal lacks the Contributor role on the subscription (see Create a Service Principal).</td></tr><tr><td><code>StorageAccountAlreadyTaken</code></td><td>The name is in use. Change <code>SA</code> and run step 5 again.</td></tr><tr><td><code>The subscription ... could not be found</code></td><td>The subscription ID does not belong to this tenant. Check both values.</td></tr><tr><td><code>ImportError: No module named expat</code></td><td>A Homebrew Python bug on macOS, not a problem with your command. Use the <code>container-rm</code> commands above, or fix it with <code>brew install expat &#x26;&#x26; brew reinstall python@3.14 &#x26;&#x26; brew reinstall azure-cli</code>, then open a new terminal.</td></tr></tbody></table>

</details>

{% hint style="info" %}
**Note:**

* Don't use the Terraform state storage account (`storage_account_name` in `input.yaml`) as the filestore; they are separate.
* Never paste the client secret or storage key into chat, tickets or repository files, and stop any screen share before showing them.
* The destroy job does not delete this storage account. Delete it (`az group delete -n hcm-filestore-rg`) when you no longer need it.
* If you rotate the storage key, update `AZURE_FILESTORE_ACCOUNT_KEY` in GitHub too, or uploads stop working.
{% endhint %}

{% hint style="info" %}
**Done when:** `az storage container-rm list` shows `egov-filestore` with public access `None`, and you have the account name and key.
{% endhint %}
{% endstep %}

{% step %}
### Fork GitHub Repositories

Fork these two repositories into your GitHub account or organisation:

<table><thead><tr><th width="196.640625">Repository</th><th width="163.7890625">Branch you need</th><th>Used for</th></tr></thead><tbody><tr><td><a href="https://github.com/egovernments/health-campaign-devops">egovernments/health-campaign-devops</a></td><td><code>release-githubactions-azure</code></td><td>Terraform, Helm values and the install workflow</td></tr><tr><td><a href="https://github.com/egovernments/health-campaign-config">egovernments/health-campaign-config</a></td><td><code>DEMO</code></td><td>Persister, indexer and PDF configs read by git-sync</td></tr></tbody></table>

For each repository, do the following:

1. Open the repository on GitHub and click Fork.
2. Under Owner, choose your own GitHub account. Don't pick an organisation unless you mean to share the fork with that team.
3. Keep the repository name as it is.
4. Untick "Copy the `master` branch only". If you leave it ticked, the fork has no `release-githubactions-azure` or `DEMO` branch and the later steps fail.
5. Click Create fork.
6. In the fork, open the branch selector and switch to the branch in the table above: `release-githubactions-azure` for health-campaign-devops and `DEMO` for health-campaign-config.
7. Check that the banner under the branch name says "This branch is up to date with egovernments/…". If it says the branch is behind, click Sync fork → Update branch.

Already forked? If the Owner list shows your account greyed out with _"fork already exists"_, don't create another fork. Go to `github.com/<your-account>/health-campaign-devops` (or `health-campaign-config`), open Branches and check that the branch you need is listed. If it is, switch to it and check the sync banner as in step 7. If it isn't, the old fork was made with "Copy the master branch only" ticked: delete it, or add the branch from the upstream repository, then fork again.

{% hint style="info" %}
**Note:** A fork of a public repository is always public. That is fine for health-campaign-config, which holds only configs. The health-campaign-devops fork will later hold an SSH private key in `egov-demo-azure-secrets.yaml`, so for anything beyond a throwaway demo, copy the DevOps repository into a private repository instead of forking it (GitHub Import repository, or clone it and push all branches to a new private repository), and add the secrets there.
{% endhint %}

{% hint style="info" %}
**Done when:** Both forks exist, and each shows "This branch is up to date" on `release-githubactions-azure` and `DEMO`.
{% endhint %}
{% endstep %}

{% step %}
### Add Azure Keys to GitHub Repository

The workflow reads all Azure and database credentials from GitHub repository secrets, so they are never written into a file in the repository.

1. Open your forked health-campaign-devops repository on GitHub.
2. Click Settings (top bar of the repository). If you don't see it, you are not an admin of that repository.
3. In the left menu, scroll down to the Security and quality section, expand Secrets and variables, and click Actions under it. Don't use the other Actions entry higher up the menu; that one is for workflow permissions and runners, not secrets.
4. On the Secrets tab, under Repository secrets, click New repository secret.
5. Enter the Name exactly as in the table below, paste the value into Secret, and click Add secret.
6. Repeat for all seven secrets.

<table><thead><tr><th width="173.640625">Secret name</th><th width="160.01953125">Value</th><th>Where to find it</th></tr></thead><tbody><tr><td><code>ARM_CLIENT_ID</code></td><td>Service principal client (app) ID</td><td>Azure portal → Microsoft Entra ID → App registrations → your app → Application (client) ID. It is <code>appId</code> in the output of <code>az ad sp create-for-rbac</code>.</td></tr><tr><td><code>ARM_CLIENT_SECRET</code></td><td>Service principal client secret</td><td>Shown only once when it is created (<code>password</code> in the <code>az ad sp create-for-rbac</code> output, or App registrations → Certificates &#x26; secrets). If you lost it, create a new one.</td></tr><tr><td><code>ARM_TENANT_ID</code></td><td>Microsoft Entra (Azure AD) tenant ID</td><td>App registration overview → Directory (tenant) ID, or <code>az account show --query tenantId -o tsv</code></td></tr><tr><td><code>ARM_SUBSCRIPTION_ID</code></td><td>Subscription to install into</td><td>Azure portal → Subscriptions, or <code>az account show --query id -o tsv</code></td></tr><tr><td><code>DB_PASSWORD</code></td><td>A new password for the PostgreSQL admin user</td><td>Choose it yourself. Terraform (<code>sample-azure/variables.tf</code>) only accepts a password that is 6 to 16 characters, starts with a lowercase letter, and uses only lowercase letters, numbers, <code>@</code> or <code>#</code> (no capitals or other symbols). Example pattern: <code>hcm2026demo#db</code> (don't use this exact value).</td></tr><tr><td><code>AZURE_FILESTORE_ACCOUNT_NAME</code></td><td>Name of the filestore storage account</td><td>The account you created in Create the Filestore Storage Account</td></tr><tr><td><code>AZURE_FILESTORE_ACCOUNT_KEY</code></td><td>An access key of that storage account</td><td>Storage account → Security + networking → Access keys → key1, or <code>az storage account keys list -g &#x3C;resource_group> -n &#x3C;account> --query [0].value -o tsv</code></td></tr></tbody></table>

When you are done, the Repository secrets list shows all seven names. GitHub never shows a secret's value again; to change one, click it and choose Update secret.

<details>

<summary><strong>Troubleshooting: the workflow fails at login or secrets</strong></summary>

* Any `ARM_*` secret missing or wrong → the workflow fails at Azure Login.
* `DB_PASSWORD` or either `AZURE_FILESTORE_*` secret missing → it fails at Inject secrets.
* Login works, but Terraform fails with an authorisation error → the service principal lacks the Contributor or User Access Administrator role (see [Create a Service Principal](steps.md#create-a-service-principal)).

</details>

{% hint style="info" %}
**Note:**

* Names are case-sensitive. Add them as Repository secrets, not Environment secrets or Variables, or the workflow won't see them.
* Paste only the value: no quotes, no `NAME=` prefix, no trailing space or new line.
* Never put these values in `input.yaml`, `egov-demo-azure-secrets.yaml` or any other file in the repository, and don't share them in chat or tickets. Leave the placeholders in the secrets file as they are; the workflow fills them in at run time.
* Client secrets expire (often after 6–24 months). When it expires, create a new one and update `ARM_CLIENT_SECRET`.
{% endhint %}

{% hint style="info" %}
**Done when:** The Repository secrets list shows all seven names.
{% endhint %}
{% endstep %}

{% step %}
### Enable GitHub Actions

GitHub turns workflows off in a new fork. Until you enable them, the Actions tab shows "Workflows aren't being run on this forked repository" and nothing runs when you push.

When to do it: after the GitHub secrets are added (previous step). Enabling Actions does not start anything by itself; the install starts on the next push to `release-githubactions-azure`.

1. Open your forked health-campaign-devops repository and click the Actions tab.
2. Click I understand my workflows, go ahead and enable them.
3. Check that the left-hand list shows DIGITClusterworkflow-Azure (the Azure install). It also shows DIGITClusterworkflow, the AWS install; you don't use that one.
4. Go to Settings → Actions → General (the Actions entry higher up the left menu, not the one under Secrets and variables) and check that Actions permissions are set to Allow all actions and reusable workflows. The workflow uses public actions such as `actions/checkout`, so a stricter setting makes it fail at the first step.

How each workflow is triggered (from the workflow files):

| Workflow                   | Install runs on a push to                                         | "Run workflow" button                                       |
| -------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------- |
| DIGITClusterworkflow-Azure | `release-githubactions-azure` (and `githubactions-azure-hcm-2.2`) | Only for destroy: type `destroy` to remove the installation |
| DIGITClusterworkflow (AWS) | `master` and `release-githubactions`                              | Only for destroy                                            |

{% hint style="info" %}
**Note:**

* The Run workflow button does not install anything; it only runs the destroy job when you type `destroy`. To install, push to `release-githubactions-azure` (see Trigger Installation).
* Don't push to `master` or `release-githubactions` in this fork. That starts the AWS workflow, which fails because the fork has no AWS secrets.
* Every push to `release-githubactions-azure` starts a new install run, so finish Modify Configuration Files, Configure Infrastructure-as-code and Generate SSH Key Pair first and push them together.
{% endhint %}

{% hint style="info" %}
**Done when:** The Actions tab lists DIGITClusterworkflow-Azure instead of the "Workflows aren't being run" message.
{% endhint %}
{% endstep %}

{% step %}
### Modify Configuration Files

Make these repository/branch changes before installation; changing the configuration repository link in the DevOps repository after installation without understanding the impact will lead to failure in the application functionality.

Work on the `release-githubactions-azure` branch of your health-campaign-devops fork, and open `health-campaign-devops/config-as-code/environments/egov-demo-azure.yaml`. The Azure workflow sets `DIGIT_ENV_NAME=egov-demo-azure`, so it uses this file and not `egov-demo.yaml`.

1\. Point every git-sync at your config fork. These 8 services read configs from `health-campaign-config` through a `gitSync` block:

<table><thead><tr><th width="209.78515625">Service (top-level key)</th><th>What it reads</th></tr></thead><tbody><tr><td><code>egov-persister</code></td><td>Persister configs (writes to the DB)</td></tr><tr><td><code>egov-indexer</code></td><td>Indexer configs (writes to Elasticsearch)</td></tr><tr><td><code>pdf-service</code></td><td>PDF data and format configs</td></tr><tr><td><code>report</code></td><td>Report definitions</td></tr><tr><td><code>egov-searcher</code></td><td>Search definitions</td></tr><tr><td><code>egov-data-uploader</code></td><td>Upload definitions</td></tr><tr><td><code>dashboard-analytics</code></td><td>DSS dashboard configs</td></tr><tr><td><code>dashboard-ingest</code></td><td>DSS ingest configs</td></tr></tbody></table>

In each one, change the `repo` from `egovernments` to your GitHub account, and keep the branch as `DEMO`. In the examples below, replace `<your-github-account>` with your GitHub user or organisation name.

##### Example: one service, before and after

Before (as it is in the repository):

```
egov-persister:
  replicas: 1
  heap: '-Xmx256m -Xms256m'
  images:
    - egovio/egov-persister
  initContainers:
    gitSync:
      repo: "git@github.com:egovernments/health-campaign-config"      ##### Change repo url with Your fork Repo url
      branch: "DEMO"                                    ##### Change repo branch with Your fork Repo branch
```

After (only the account name in `repo` changes):

```
egov-persister:
  replicas: 1
  heap: '-Xmx256m -Xms256m'
  images:
    - egovio/egov-persister
  initContainers:
    gitSync:
      repo: "git@github.com:<your-github-account>/health-campaign-config"      ##### Change repo url with Your fork Repo url
      branch: "DEMO"                                    ##### Change repo branch with Your fork Repo branch
```

##### Example: all 8 services after the change

Other keys in each block (heap, paths, images) are left out here; don't remove them from the file. Only the `repo` lines change.

```
egov-indexer:
  initContainers:
    gitSync:
      repo: "git@github.com:<your-github-account>/health-campaign-config"
      branch: "DEMO"

egov-persister:
  initContainers:
    gitSync:
      repo: "git@github.com:<your-github-account>/health-campaign-config"
      branch: "DEMO"

egov-data-uploader:
  initContainers:
    gitSync:
      repo: "git@github.com:<your-github-account>/health-campaign-config"
      branch: "DEMO"

egov-searcher:
  initContainers:
    gitSync:
      repo: "git@github.com:<your-github-account>/health-campaign-config"
      branch: "DEMO"

dashboard-analytics:
  initContainers:
    gitSync:
      repo: "git@github.com:<your-github-account>/health-campaign-config"
      branch: "DEMO"

dashboard-ingest:
  initContainers:
    gitSync:
      repo: "git@github.com:<your-github-account>/health-campaign-config"
      branch: "DEMO"

report:
  initContainers:
    gitSync:
      repo: "git@github.com:<your-github-account>/health-campaign-config"
      branch: "DEMO"

pdf-service:
  initContainers:
    gitSync:
      repo: "git@github.com:<your-github-account>/health-campaign-config"
      branch: "DEMO"
```

##### Change all 8 at once from the terminal

Run this from the root of your `health-campaign-devops` clone. First replace `<your-github-account>` with your GitHub user or organisation name, without the `< >` (macOS `sed`; on Linux use `sed -i` without the `''`):

```
F=config-as-code/environments/egov-demo-azure.yaml
GH=<your-github-account>
sed -i '' "s#git@github.com:egovernments/health-campaign-config\"#git@github.com:$GH/health-campaign-config\"#g" $F
```

Check the result. The first command should print `8` and the second `0`:

```
grep -c "git@github.com:$GH/health-campaign-config\"" $F
grep -c 'git@github.com:egovernments/health-campaign-config"' $F
```

Common mistakes

* Using the HTTPS address (`https://github.com/<your-github-account>/health-campaign-config`). git-sync uses SSH, so keep the `git@github.com:` form.
* Adding `.git` or a trailing `/`, or changing the branch to `master`. Keep `health-campaign-config` and `DEMO` exactly.
* Changing only persister, indexer and pdf-service. All 8 must point to your fork.
* Editing `egov-demo.yaml` (the AWS file) instead of `egov-demo-azure.yaml`.

Optional, MDMS: `egov-mdms-service` reads master data from `egovernments/health-campaign-mdms` (branch `DEMO`). Leave it as is unless you forked that repository to change master data; if you did, change its `repo` the same way.

Leave these as they are: `audit-service` reads `egovernments/configs` (branch `UNIFIED-DEV`), and some `persist-yml-path` values point to `https://raw.githubusercontent.com/egovernments/...`. These are shared configs and do not need your fork.

2\. Filestore. Under the top-level `egov-filestore:` key, check that `fixed-bucketname` matches the container you created in Create the Filestore Storage Account (default: `egov-filestore`) and that `is-azure-storage-enabled: true`. Keep these as real booleans (`true`/`false`, without quotes). The `fixed-bucketname: "egov-rainmaker"` under `egov-malware-detection` is not the filestore container; leave it.

3\. Malware alert e-mail. Under `egov-malware-detection`, set `mail-alert-recipients` to your team's address, so alerts don't go to someone outside your installation.

4\. Leave the placeholders at the top alone. `<domain_name>`, `<db_host_name>` and `<db_name>` are filled in by the workflow: from `input.yaml` (`init-azure.go`) and from the Terraform output (`envYAMLUpdater.go`). Set the values in `input.yaml` in the next step instead.

5\. Commit and push to `release-githubactions-azure` in your fork. Clone the fork, edit `config-as-code/environments/egov-demo-azure.yaml` in your editor, then check and push the change:

```
git clone -b release-githubactions-azure https://github.com/<your-github-account>/health-campaign-devops.git
cd health-campaign-devops
git diff
git add config-as-code/environments/egov-demo-azure.yaml
git commit -m "Point git-sync to my health-campaign-config fork"
git push origin release-githubactions-azure
```

{% hint style="info" %}
**Note:** Every push to `release-githubactions-azure` starts the install workflow (`DIGITClusterworkflow-Azure` runs on push to that branch). If you still have the infrastructure, SSH key or secrets steps to do, make those changes first and push them together, or hold the push until Trigger Installation.
{% endhint %}

{% hint style="info" %}
**Done when:** `grep -c 'egovernments/health-campaign-config"'` on the file returns 0, and the change is committed locally (not pushed).
{% endhint %}
{% endstep %}

{% step %}
### Configure Infrastructure-as-code

Open `health-campaign-devops/infra-as-code/terraform/sample-azure/input.yaml` on the `release-githubactions-azure` branch of your fork. The workflow reads this file and copies the values into `terraform.tfvars`, the environment file and the Terraform state settings (`init-azure.go`), so edit only `input.yaml`; leave the `<placeholders>` in `terraform.tfvars` as they are.

The file in the repository already has example values (for example `hcm-v22-aks`). Replace every one with your own, so you don't collide with another team's install.

| Key                      | What it is                                                            | Rules                                                                                                                  | Example                         |
| ------------------------ | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| `cluster_name`           | Name of the AKS cluster                                               | Lowercase letters, numbers and hyphens                                                                                 | `hcm-demo-aks`                  |
| `resource_group`         | Resource group for the cluster, database, network and Terraform state | The workflow creates it if it doesn't exist. Use a different group from the filestore one, e.g. not `hcm-filestore-rg` | `hcm-demo-rg`                   |
| `location`               | Azure region                                                          | Same region as the filestore storage account. List with `az account list-locations -o table`                           | `centralindia`                  |
| `db_name`                | PostgreSQL database name                                              | Letters and numbers only                                                                                               | `hcmdemodb`                     |
| `db_username`            | PostgreSQL admin user                                                 | Letters and numbers only. Azure rejects reserved names such as `admin`, `administrator`, `root`, `guest` and `public`  | `hcmdemoadmin`                  |
| `domain_name`            | The address DIGIT will be served on                                   | A domain or subdomain you control at your DNS provider. You point it at the cluster in Configure Domain Name           | `test-helath.hcm-v22.digit.org` |
| `storage_account_name`   | Storage account for the Terraform state (not the filestore)           | Globally unique, 3–24 lowercase letters and numbers. The workflow creates it if it doesn't exist                       | `hcmdemotfstate01`              |
| `storage_container_name` | Container for the state file                                          | Lowercase letters, numbers and hyphens. Created by the workflow                                                        | `hcm-demo-tfstate`              |
| `environment`            | Tag added to the Azure resources                                      | Any short name                                                                                                         | `hcm-demo`                      |

Check a storage account name before you use it (after signing in as in Create the Filestore Storage Account):

```
az storage account check-name -n hcmdemotfstate01 -o table
```

The database password is not set here. It comes from the `DB_PASSWORD` GitHub secret.

{% hint style="info" %}
**Note:**

* Set `domain_name` before you push; the file has a "TODO: set your real domain" comment because the example domain is not yours.
* Don't reuse the filestore storage account or its resource group here. The Terraform state account and the filestore account are separate.
* Don't change these values after the first install: a new `cluster_name`, `resource_group` or state account makes Terraform create a second set of resources instead of updating the first.
* Pushing to `release-githubactions-azure` starts the install, so commit this file together with the other changes (see Modify Configuration Files).
{% endhint %}

{% hint style="info" %}
**Done when:** Every value in `input.yaml` is your own, and the storage account name is available.
{% endhint %}
{% endstep %}

{% step %}
### Generate SSH Key Pair

Method A: Use an online SSH key generator. (Note: This is not recommended for production setups, only for demo purposes.)

Method B: Use OpenSSL commands:

```
ssh-keygen -t rsa -b 4096 -m PEM -N "" -C "hcm-git-sync" -f private_key.pem
mv private_key.pem.pub ssh_public_key
```

Run this outside the repository folder (for example in `~/.ssh`), so the key files can't be committed by mistake. Use 4096 bits: GitHub rejects RSA keys shorter than 3072 bits ("Key is too short"), and `openssl genpkey -algorithm RSA` creates only 2048 bits by default. `-m PEM` writes the key with a `-----BEGIN RSA PRIVATE KEY-----` line, the same format as the placeholder in the secrets file.

* Navigate to `config-as-code/environments` and open egov-demo-azure-secrets.yaml.
*   Under `cluster-configs.secrets.git-sync`, put the private key (the contents of `private_key.pem`) under `ssh: |`, replacing everything from the BEGIN line to the END line. Indent every line of the key by the same 16 spaces, and keep `known-hosts` as it is:

    ```
            git-sync:
                ssh: |
                    -----BEGIN RSA PRIVATE KEY-----
                    MIIJKQIBAAKCAgEA...
                    ...
                    -----END RSA PRIVATE KEY-----

                known-hosts: github.com ssh-rsa AAAA...
    ```

    The `ssh-rsa ...` line from `ssh_public_key` does not go here; it goes to GitHub (below). To paste the key with the right indentation, run this in the folder with the key and paste the result:

    ```
    sed 's/^/                /' private_key.pem | pbcopy
    ```

    Check the indentation before you commit. Editors often auto-indent the first pasted line, so the BEGIN line ends up deeper than the rest:

    ```
    grep -nE "^ *-----(BEGIN|END) RSA" health-campaign-devops/config-as-code/environments/egov-demo-azure-secrets.yaml | cat -et
    ```

    Both lines must start with exactly 16 spaces. If the BEGIN line has more, delete the extra spaces.
* Add the public key to GitHub, as described below.
* Leave the DB passwords (`demo123456`) and the filestore placeholders in this file as they are. The workflow replaces them with your GitHub secrets at run time, so the real values are never committed.
* Do not commit private\_key.pem or ssh\_public\_key, and do not commit a real private key to a public fork.

##### Copy the public key to GitHub

git-sync clones `health-campaign-config` (your fork), `health-campaign-mdms` and `configs` over SSH using the private key in the secrets file. GitHub only lets it in if the matching public key is registered to a GitHub account that can read those repositories. Without it, the persister, indexer, MDMS and other pods stay stuck in `Init` with `Permission denied (publickey)` in the git-sync logs.

1.  Copy the public key to the clipboard (run this in the folder where you generated the key):

    ```
    pbcopy < ssh_public_key
    ```

    On Linux or Windows, print it with `cat ssh_public_key` and copy the single line that starts with `ssh-rsa`.
2. On GitHub, click your profile picture (top right) → Settings. This is your account settings, not the repository settings.
3. In the left menu, under Access, click SSH and GPG keys.
4. Click New SSH key.
5. Title: something you will recognise later, e.g. `hcm-azure-demo git-sync`. Key type: Authentication Key. Key: paste (Cmd+V).
6. Click Add SSH key, and confirm with your GitHub password or 2FA if asked.

Check that it works from your machine:

```
ssh -i private_key.pem -o IdentitiesOnly=yes -T git@github.com
```

You should see `Hi <your-github-account>! You've successfully authenticated, but GitHub does not provide shell access.` If it says `Permission denied (publickey)`, the public key was not added, or it does not match the private key.

{% hint style="info" %}
**Note:**

* An account SSH key can read and write every repository that account can access. For a shared or long-running install, create a separate GitHub user (a "machine user") with read access only to the repositories git-sync needs, and add the key to that user instead of your personal account.
* A repository deploy key (repository Settings → Deploy keys) is limited to one repository, so it is not enough here: git-sync also clones `health-campaign-mdms` and `configs`.
* When you destroy the installation, delete the key under SSH and GPG keys.
* Never paste the private key (`private_key.pem`) into GitHub's SSH key page. Only the `ssh-rsa ...` public key goes there.
{% endhint %}

Keep the private key private

A fork of a public repository is public. If you commit the secrets file with a real private key and push it, anyone can read the key. If a private key was ever pushed to a public repository, delete its public key from GitHub → SSH and GPG keys straight away, make a new pair, and put the new private key in the secrets file.

##### Check git-sync on the cluster (after the install)

git-sync runs as an init container called `git-sync` in egov-persister, egov-indexer, pdf-service, report, egov-searcher, egov-data-uploader, dashboard-analytics, dashboard-ingest, egov-mdms-service and audit-service. If it cannot clone, those pods stay in `Init:0/1` or `Init:CrashLoopBackOff`.

```
kubectl get pods -n egov | grep Init
kubectl logs -n egov <pod-name> -c git-sync --tail=20
```

<table><thead><tr><th width="258.0078125">git-sync log says</th><th>Fix</th></tr></thead><tbody><tr><td><code>Permission denied (publickey)</code> or <code>Could not read from remote repository</code></td><td>Add the public key to GitHub (above) and check it with <code>ssh -T</code>. Then restart the pods; you don't need to reinstall: <code>kubectl delete pod -n egov &#x3C;pod-name></code></td></tr><tr><td><code>Repository not found</code> or a branch error</td><td>The git-sync URL or branch in the env file is wrong (step 6). Fix it, commit and push to redeploy</td></tr><tr><td><code>invalid format</code> / <code>error in libcrypto</code></td><td>The key in the secrets file is malformed or badly indented. Fix it, commit and push to redeploy</td></tr></tbody></table>

When git-sync works, the pods move from `Init` to `Running`, and `kubectl get pods -n egov | grep Init` prints nothing.

<details>

<summary><strong>Troubleshooting</strong></summary>

<table><thead><tr><th width="196.65625">Problem</th><th>Cause and fix</th></tr></thead><tbody><tr><td>GitHub says "Key is too short" when you add the key</td><td>The key is 2048-bit (the <code>openssl genpkey</code> default). Generate a new 4096-bit key with the <code>ssh-keygen</code> command above, and replace the private key in the secrets file too.</td></tr><tr><td>git-sync logs show <code>Permission denied (publickey)</code> or <code>Could not read from remote repository</code></td><td>The public key is not on GitHub, or the secrets file has a different key. Compare fingerprints: <code>ssh-keygen -l -f ssh_public_key</code> and <code>ssh-keygen -y -f private_key.pem | ssh-keygen -l -f -</code> must show the same <code>SHA256:</code> value.</td></tr><tr><td>git-sync logs show <code>invalid format</code> or <code>error in libcrypto</code></td><td>The <code>ssh-rsa ...</code> public key was pasted under <code>ssh: |</code> instead of the private key, or the key lines are not all indented by the same amount.</td></tr></tbody></table>

</details>

{% hint style="info" %}
**Done when:** `ssh -T git@github.com` with the key greets your account, the private key is in the secrets file, and the key files are outside the repository.
{% endhint %}
{% endstep %}

{% step %}
### Trigger Installation

The install starts when you push to the branch the workflow listens on: `release-githubactions-azure` (set under `on: push: branches:` in `.github/workflows/create_cluster_azure.yaml`).

##### Check before you push

* All seven repository secrets are added (step 4) and Actions is enabled (step 5).
* All 8 git-sync `repo` lines in `egov-demo-azure.yaml` point to your config fork (step 6).
* `input.yaml` has your own values, and `domain_name` is spelt the way you want it (step 7).
* The private key is in `egov-demo-azure-secrets.yaml`, its public key is on GitHub, and the key files themselves are not in the repository folder (step 8).
* Every `yaml-file:` line in the workflow points to `infra-as-code/terraform/sample-azure/input.yaml`.

Using Claude Code?

Ask it to run the pre-flight check, or run it yourself: `python3 ~/.claude/skills/hcm-install/scripts/preflight.py --repo . --cloud azure`. Fix every FAIL before you push.

##### Push

```
git status
git add .github/workflows/create_cluster_azure.yaml config-as-code/environments/egov-demo-azure.yaml config-as-code/environments/egov-demo-azure-secrets.yaml infra-as-code/terraform/sample-azure/input.yaml
git commit -m "Azure install configuration"
git push origin release-githubactions-azure
```

Add files by name, not with `git add .`, so key files or other local files are not committed by mistake.

##### Watch the run

Open the Actions tab of your fork and click the newest DIGITClusterworkflow-Azure run. Its jobs run in this order:

<table><thead><tr><th width="213.8515625">Job</th><th>What it does</th></tr></thead><tbody><tr><td>Input_validation</td><td>Reads <code>input.yaml</code> and fills it into the Terraform and environment files</td></tr><tr><td>Terraform_Infra_Creation</td><td>Creates the resource group, Terraform state, network, AKS and PostgreSQL</td></tr><tr><td>DIGIT-deployment</td><td>Injects the secrets and deploys the DIGIT services; the last step prints the load balancer IP</td></tr></tbody></table>

<details>

<summary><strong>Troubleshooting: the run fails</strong></summary>

| Failed job / step                                                                                          | Likely cause                                                                                                                                                                        |
| ---------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Input\_validation → Convert YAML to ENV                                                                    | The workflow cannot read `input.yaml`: a wrong path in a `yaml-file:` line, or invalid YAML in `input.yaml`.                                                                        |
| Terraform\_Infra\_Creation → Terraform Plan - Infra creation: `Invalid value for variable` … `db_password` | The `DB_PASSWORD` secret breaks the password rules: 6–16 characters, starts with a lowercase letter, only lowercase letters, numbers, `@` or `#`. Update the secret and push again. |
| Terraform\_Infra\_Creation → Azure Login                                                                   | An `ARM_*` secret is missing or wrong (step 4).                                                                                                                                     |
| Terraform → authorization error                                                                            | The service principal lacks Contributor or User Access Administrator (step 1).                                                                                                      |
| DIGIT-deployment → Inject secrets                                                                          | `DB_PASSWORD` or an `AZURE_FILESTORE_*` secret is missing (step 4).                                                                                                                 |
| Pods stuck in `Init` after deployment                                                                      | git-sync cannot clone: check the key and the public key on GitHub (step 8).                                                                                                         |

To retry after a fix, commit the fix and push again.

With Claude Code, ask _"why did my Azure install fail?"_: the hcm-install skill reads the failed job and step and matches it to a cause. It cannot read the log text without your login, so it may ask you to paste the `Error:` lines.

</details>

{% hint style="info" %}
**Done when:** All three jobs are green and the last step prints the load balancer IP.
{% endhint %}
{% endstep %}

{% step %}
### Configure Domain Name

Connect to the Kubernetes cluster from your local machine using the command below:

```
az aks get-credentials --resource-group <resource_group> --name <cluster_name>
```

Get the IP address of the nginx-ingress-controller (it runs in the `default` namespace; the DIGIT services run in `egov`). The last step of the workflow also prints it.

```
kubectl get svc nginx-ingress-controller -n default -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
```

Point your domain (the `domain_name` from input.yaml) at the displayed IP at your domain provider. e.g. GoDaddy domain provider

{% hint style="info" %}
**Done when:** `nslookup <domain_name>` returns the load balancer IP and the site opens in a browser.
{% endhint %}
{% endstep %}

{% step %}
### Create Service Secrets

Some services need secrets that are not in the repository and are not created by the installer. Without them the pods stay in `CreateContainerConfigError`.

| Secret                   | Key                            | Needed by                           | Required?                                                                                                        |
| ------------------------ | ------------------------------ | ----------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `project-factory`        | `basesecret`                   | project-factory (campaign creation) | Yes: the pod does not start without it                                                                           |
| `egov-notification-push` | `fcm-service-account-key-json` | egov-notification-push              | Only if push notifications are turned on                                                                         |
| `docker-registry-secret` | Docker Hub login               | Every chart (image pull secret)     | Recommended: without it all images are pulled anonymously and Docker Hub can refuse with `429 Too Many Requests` |

##### Check what is missing

```
kubectl get pods -n egov | grep -E "CreateContainerConfigError|ImagePullBackOff"
kubectl describe pod <pod-name> -n egov | grep -A3 Events
```

The events show the exact secret name, e.g. `Error: secret "project-factory" not found`.

##### project-factory

Get the `basesecret` value from the DevOps team or HCM Product Engineering. Create the secret without the value appearing on screen or in shell history:

```
read -s "BS?project-factory basesecret: "; echo
kubectl create secret generic project-factory -n egov --from-literal=basesecret="$BS"
unset BS
```

For a new demo environment with no data that will not share data with another environment, you can generate a value instead:

```
openssl rand -hex 32 | tr -d '\n' | kubectl create secret generic project-factory -n egov --from-file=basesecret=/dev/stdin
```

Don't change it later

`basesecret` encrypts the user credentials project-factory stores. Changing it on a running environment makes existing credentials unreadable. Decide on the value before you create the first campaign.

The pods pick the secret up on their next retry (about a minute). Check with `kubectl get pods -n egov | grep project-factory`: both should be `1/1 Running`.

##### Docker Hub pull secret

Create a Docker Hub access token (hub.docker.com → Account settings → Personal access tokens, Public Repo Read-only, with an expiry date), then:

```
read "DH_USER?Docker Hub username: "
read -s "DH_TOKEN?Docker Hub access token: "; echo
kubectl create secret docker-registry docker-registry-secret -n egov \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username="$DH_USER" --docker-password="$DH_TOKEN"
unset DH_TOKEN
```

##### Push notifications (optional)

```
kubectl create secret generic egov-notification-push -n egov \
  --from-file=fcm-service-account-key-json=<firebase-service-account.json>
```

Push notifications are off by default (`egov-notification-push.fcm-enabled: "false"`). To turn them on, set it to `"true"` and create the Firebase secret.

<details>

<summary><strong>Troubleshooting: pods still failing after the install</strong></summary>

| Pods / log                                                                                                                                 | Cause                                                                                                                  | Fix                                                                                                                                                                                                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| persister, indexer, pdf-service, dashboard-\* in `Init:CrashLoopBackOff`; git-sync log: `Could not read from remote repository`            | The git-sync public key is not on GitHub                                                                               | Add it (step 8); test with `ssh -i <private key> -o IdentitiesOnly=yes -T git@github.com`; then `kubectl delete pod -l app=<name> -n egov`                                                                                                                                                        |
| egov-filestore, egov-malware-detection: `Storage Key is not a valid base64 encoded string`                                                 | `AZURE_FILESTORE_ACCOUNT_KEY` has a trailing space or newline (a valid key is exactly 88 characters), or a wrong value | Copy the key with `... -o tsv \| tr -d '\n' \| pbcopy` and paste it into the GitHub secret with nothing after it, then redeploy. To fix the running cluster at once, strip the whitespace from the `egov-filestore` secret's `awssecretkey` and restart egov-filestore and egov-malware-detection |
| egov-enc-service (`JSONObject["tenant"] not found`), egov-user, individual, workflow, inbox (`Error occurred while fetching MDMS Configs`) | MDMS has no data yet                                                                                                   | Load the seed data (Setup system data), then restart egov-enc-service first and the others after it                                                                                                                                                                                               |
| Many pods `ErrImagePull`; events: `429 Too Many Requests`                                                                                  | Anonymous Docker Hub pull limit                                                                                        | Create `docker-registry-secret` (above), or wait for the limit to reset. Don't delete all pods at once; restart only the deployments that need it                                                                                                                                                 |
| Pods `Pending`; events: `Insufficient memory`                                                                                              | The nodes are full                                                                                                     | Add a node or use a larger VM size in the node pool                                                                                                                                                                                                                                               |

</details>

{% hint style="info" %}
**Done when:** `kubectl get pods -n egov | grep -v Running` shows nothing left in `CreateContainerConfigError` or `ImagePullBackOff`, and both `project-factory` pods are `1/1 Running`.
{% endhint %}
{% endstep %}
{% endstepper %}

## Removing The Installation

Removing the installation deletes the AKS cluster, the PostgreSQL database with all its data, the network and, if you delete the resource group, the uploaded files and the Terraform state. It cannot be undone.

Before you start

* Back up anything you need: database data, files in the filestore, configuration.
* Check that no one else uses the environment. Subscriptions are often shared; ask the owner first.
* Make sure you have the right names. Every other resource group in the subscription must stay as it is.

##### 1. Find the resources that belong to the installation

Everything the install creates is in the `resource_group` from `input.yaml`. AKS also creates a node resource group named `MC_<resource_group>_<cluster_name>_<location>`.

```
az account show --query name -o tsv
az aks list --query "[].{name:name,rg:resourceGroup}" -o table
az resource list -g <resource_group> --query "[].{name:name,type:type}" -o table
```

You should see the cluster, the PostgreSQL server and its private DNS zone, the VNet, NAT gateway, public IP, the Terraform state storage account and the filestore storage account.

##### 2a. Destroy with the workflow

Use this only in the fork and branch that created the cluster: its `infra-as-code/terraform/sample-azure/input.yaml` must have the same `cluster_name` and `resource_group` as the cluster you want to remove. Terraform destroys only what its state file records; from another fork it finds nothing, or the wrong environment.

1. Find the branch the install ran from. Open the Actions tab of that fork, choose DIGITClusterworkflow-Azure and look at the branch of the successful install run. It is usually `release-githubactions-azure`, but it can be any branch listed under `on: push: branches:` in `.github/workflows/create_cluster_azure.yaml`. Open `infra-as-code/terraform/sample-azure/input.yaml` on that branch and check that `cluster_name`, `resource_group` and `storage_account_name` match the cluster you want to remove.
2. Click Run workflow, pick that branch under _Use workflow from_, type `destroy` and click Run workflow. A new run marked _Manually run by \<you>_ appears at the top of the list.
3. When the run is green, delete what the destroy job leaves behind: the Terraform state storage account, the filestore storage account and the resource group (step 3).

<details>

<summary><strong>Troubleshooting: There is no Run workflow button</strong></summary>

GitHub shows Run workflow only when `create_cluster_azure.yaml`, with its `workflow_dispatch` trigger is on the fork's default branch (Settings → General → Default branch).

* Switch the default branch to the install branch (the arrows button next to the branch name), run destroy, then switch it back.
* Or start the run from a terminal without changing settings: `gh workflow run create_cluster_azure.yaml --repo <your-github-account>/health-campaign-devops --ref <install-branch> -f destroyCommand=destroy`
* Do not copy the Azure workflow file to `master` to make the button appear: a push to `master` starts the AWS install workflow.

</details>

Follow the run: the destroy job deletes the load balancer, then runs `terraform destroy`, which removes the cluster, the database and the network. It takes about 10 minutes (a test run took 8). When it is green, only the Terraform state and filestore storage accounts are left in the resource group. You can also watch it from Azure:

```
az aks list --query "[?resourceGroup=='<resource_group>'].{name:name,state:provisioningState}" -o table
```

##### 2b. Or delete the resource group directly

Use this when you no longer have the fork that created the cluster, or the destroy run fails. It removes everything in the resource group in one step, including the Terraform state and the filestore.

```
az group delete --name <resource_group> --yes --no-wait
```

Azure removes the `MC_…` node resource group together with the cluster. Deletion takes about 10–20 minutes.

##### 3. Check and clean up

```
az group list --query "[?name=='<resource_group>' || starts_with(name,'MC_<resource_group>')]" -o table
```

* Repeat until the command prints nothing. If you used 2a, delete the leftover group with the command in 2b.
* If the filestore storage account was created in a separate resource group (step 2), delete it too if you no longer need it.
* Remove the DNS record for `domain_name` at your DNS provider, and any `/etc/hosts` line you added for it.
* Remove the git-sync public key from GitHub (Settings → SSH and GPG keys) and delete the Azure secrets from your fork if you will not install again.

{% hint style="info" %}
**Done when:** The command in step 3 prints nothing, and `az aks list` no longer shows the cluster.
{% endhint %}
