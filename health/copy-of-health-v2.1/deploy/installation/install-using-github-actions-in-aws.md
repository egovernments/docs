# Install Using GitHub Actions in AWS

## **Overview**

This guide installs HCM (DIGIT Health v2.2) on AWS with a GitHub Actions workflow. You prepare an IAM user and your GitHub forks, edit a few files, and push. The workflow then creates an EKS cluster, an RDS PostgreSQL database and the network with Terraform, and deploys DIGIT on it.

{% hint style="info" %}
**Before you start**

The install creates AWS resources that cost money while they run. Use an account you are allowed to spend on, and destroy the installation when you no longer need it.
{% endhint %}

## **Prerequisites**

Before you begin, ensure you have the following:

* [x] GitHub account (to fork repositories and manage workflows)
* [x] AWS account (to deploy infrastructure)
* [x] AWS CLI installed (for authentication & deployment)
* [x] Kubectl installed (for managing Kubernetes)
* [x] Postman, for API testing after the install (optional)
* [x] The `project-factory` secret value from the DevOps team or HCM Product Engineering (needed after the install)
* [x] A domain or subdomain you can add DNS records for (e.g. at GoDaddy)

## Steps

### Steps at a glance

<table><thead><tr><th width="66.171875">#</th><th width="378.609375">Step</th><th>Where</th></tr></thead><tbody><tr><td>1</td><td>Install AWS</td><td>AWS console + terminal</td></tr><tr><td>2</td><td>Fork GitHub Repositories</td><td>GitHub</td></tr><tr><td>3</td><td>Add AWS Keys to GitHub Repository</td><td>GitHub</td></tr><tr><td>4</td><td>Enable GitHub Actions</td><td>GitHub</td></tr><tr><td>5</td><td>Modify Configuration Files</td><td>Editor</td></tr><tr><td>6</td><td>Configure Infrastructure-as-code</td><td>Editor</td></tr><tr><td>7</td><td>Generate SSH Key Pair</td><td>Terminal + GitHub</td></tr><tr><td>8</td><td>Trigger Installation</td><td>GitHub Actions</td></tr><tr><td>9</td><td>Configure Domain Name</td><td>Terminal + DNS provider</td></tr><tr><td>10</td><td>Create Service Secrets</td><td>Terminal (kubectl)</td></tr></tbody></table>

{% hint style="info" %}
**Tip -** Steps 5, 6 and 7 all change files in your fork. Make all three, then push once in step 8: every push to the install branch starts a new install run.
{% endhint %}

{% stepper %}
{% step %}
### Prepare AWS

* Prepare AWS IAM User
* Create an IAM User in your AWS account.
* Generate ACCESS\_KEY and SECRET\_KEY for the IAM user.
* Assign administrator access to the IAM user.
* Use the below command to set up the AWS profile locally:

```
aws configure --profile {profilename}
```

Fill in the key values at the respective prompts

```
AWS_ACCESS_KEY_ID: <GENERATED_ACCESS_KEY>
AWS_SECRET_ACCESS_KEY: <GENERATED_SECRET_KEY>
AWS_DEFAULT_REGION: <AWS_REGION>

export AWS_PROFILE={profilename}
```

Use the region you want to install in, for example `ap-south-1`. Any AWS region works.

Ensure the AWS Account has S3 Bucket access to the Filestore service.

{% hint style="info" %}
**Done when:** `aws sts get-caller-identity --profile <profilename>` shows your account.
{% endhint %}
{% endstep %}

{% step %}
### **Fork GitHub Repositories**

Fork these two repositories into your GitHub account or organisation:

| Repository                                                                                    | Branch you need         | Used for                                            |
| --------------------------------------------------------------------------------------------- | ----------------------- | --------------------------------------------------- |
| [egovernments/health-campaign-devops](https://github.com/egovernments/health-campaign-devops) | `release-githubactions` | Terraform, Helm values and the install workflow     |
| [egovernments/health-campaign-config](https://github.com/egovernments/health-campaign-config) | `DEMO`                  | Persister, indexer and PDF configs read by git-sync |

For each repository, do the following:

1. Open the repository on GitHub and click Fork.
2. Under Owner, choose your own GitHub account. Don't pick an organisation unless you mean to share the fork with that team.
3. Keep the repository name as it is.
4. Untick "Copy the `master` branch only". If you leave it ticked, the fork has no `release-githubactions` or `DEMO` branch and the later steps fail.
5. Click Create fork.
6. In the fork, open the branch selector and switch to the branch in the table above: `release-githubactions` for health-campaign-devops and `DEMO` for health-campaign-config.
7. Check that the banner under the branch name says "This branch is up to date with egovernments/…". If it says the branch is behind, click Sync fork → Update branch.

Already forked? If the Owner list shows your account greyed out with _"fork already exists"_, don't create another fork. Go to `github.com/<your-account>/health-campaign-devops` (or `health-campaign-config`), open Branches and check that the branch you need is listed. If it is, switch to it and check the sync banner as in step 7. If it isn't, the old fork was made with "Copy the master branch only" ticked: delete it, or add the branch from the upstream repository, then fork again.

{% hint style="info" %}
**Note:** A fork of a public repository is always public. That is fine for health-campaign-config, which holds only configs. The health-campaign-devops fork will later hold an SSH private key in `egov-demo-secrets.yaml`, so for anything beyond a throwaway demo, copy the DevOps repository into a private repository instead of forking it (GitHub Import repository, or clone it and push all branches to a new private repository), and add the secrets there.
{% endhint %}

{% hint style="info" %}
**Done when:** Both forks exist, with the `release-githubactions` and `DEMO` branches up to date.
{% endhint %}
{% endstep %}

{% step %}
### Add AWS Keys to GitHub Repository

The workflow reads the AWS credentials and region from GitHub repository secrets, so they are never written into a file in the repository.

1. Open your forked health-campaign-devops repository on GitHub and click Settings. If you don't see it, you are not an admin of that repository.

<figure><img src="../../.gitbook/assets/image (559).png" alt=""><figcaption></figcaption></figure>

2. In the left menu, scroll down to the Security and quality section, expand Secrets and variables, and click Actions under it. Don't use the other Actions entry higher up the menu; that one is for workflow permissions and runners, not secrets.
3. On the Secrets tab, under Repository secrets, click New repository secret.
4. Enter the Name exactly as in the table, paste the value into Secret, and click Add secret. Repeat for all four.

<figure><img src="../../.gitbook/assets/image (560).png" alt=""><figcaption></figcaption></figure>

| Secret name             | Value                              | Where to find it                                                                                      |
| ----------------------- | ---------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `AWS_ACCESS_KEY_ID`     | Access key ID of the IAM user      | Created in step 1 (IAM → Users → your user → Security credentials → Access keys). Starts with `AKIA`. |
| `AWS_SECRET_ACCESS_KEY` | Secret access key of the same user | Shown only once when the access key is created. If you lost it, create a new access key.              |
| `AWS_DEFAULT_REGION`    | Region to install in               | e.g. `ap-south-1`                                                                                     |
| `AWS_REGION`            | The same region                    | Must be the same value as `AWS_DEFAULT_REGION`                                                        |

The workflow takes the region only from these two secrets. Terraform, the state bucket and kubectl all use it, and the cluster is placed in the first two availability zones of that region.

{% hint style="info" %}
**Note:**

* Names are case-sensitive. Add them as Repository secrets, not Environment secrets or Variables.
* Paste only the value: no quotes, no `NAME=` prefix, no trailing space.
* Never put these values in `input.yaml`, the secrets file or any other file in the repository, and stop any screen share before pasting them.
{% endhint %}

{% hint style="info" %}
**Done when:** The Repository secrets list shows all four names.
{% endhint %}
{% endstep %}

{% step %}
### Enable GitHub Actions

* Navigate to the **release-githubactions** branch in the forked DevOps repository.
*   **Enable GitHub Actions.**

    Click on **Actions,** then click on "**I understand my workflows, go ahead and enable them":**

{% hint style="info" %}
**Done when:** The Actions tab lists DIGITClusterworkflow.
{% endhint %}

<div><figure><img src="../../.gitbook/assets/Screenshot 2024-08-01 at 4.55.18 PM.png" alt=""><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/Screenshot 2024-08-01 at 4.55.53 PM.png" alt=""><figcaption></figcaption></figure></div>
{% endstep %}

{% step %}
### Modify Configuration Files

{% hint style="info" %}
**Note:** Make these repository/branch changes before installation; changing the configuration repository link in the DevOps repository after installation without understanding the impact will lead to failure in the application functionality.
{% endhint %}

Work on the `release-githubactions` branch of your health-campaign-devops fork, and open `health-campaign-devops/config-as-code/environments/egov-demo.yaml`. The AWS workflow uses this file; `egov-demo-azure.yaml` is only for Azure.

##### 1. Point every git-sync at your config fork

These 8 services read configs from `health-campaign-config` through a `gitSync` block:

<table><thead><tr><th width="239.2890625">Service (top-level key)</th><th>What it reads</th></tr></thead><tbody><tr><td><code>egov-persister</code></td><td>Persister configs (writes to the DB)</td></tr><tr><td><code>egov-indexer</code></td><td>Indexer configs (writes to Elasticsearch)</td></tr><tr><td><code>pdf-service</code></td><td>PDF data and format configs</td></tr><tr><td><code>report</code></td><td>Report definitions</td></tr><tr><td><code>egov-searcher</code></td><td>Search definitions</td></tr><tr><td><code>egov-data-uploader</code></td><td>Upload definitions</td></tr><tr><td><code>dashboard-analytics</code></td><td>DSS dashboard configs</td></tr><tr><td><code>dashboard-ingest</code></td><td>DSS ingest configs</td></tr></tbody></table>

In each one, change the `repo` from `egovernments` to `<your-github-account>` (your GitHub user or organisation name), and keep the branch as `DEMO`.

Before:

```
egov-persister:
  initContainers:
    gitSync:
      repo: "git@github.com:egovernments/health-campaign-config"
      branch: "DEMO"
```

After:

```
egov-persister:
  initContainers:
    gitSync:
      repo: "git@github.com:<your-github-account>/health-campaign-config"
      branch: "DEMO"
```

To change all 8 at once, run this from the root of your clone. First replace `<your-github-account>` with your GitHub user or organisation name, without the `< >` (macOS `sed`; on Linux use `sed -i` without the `''`):

```
F=config-as-code/environments/egov-demo.yaml
GH=<your-github-account>
sed -i '' "s#git@github.com:egovernments/health-campaign-config\"#git@github.com:$GH/health-campaign-config\"#g" $F
```

Check the result. The first command should print `8` and the second `0`:

```
grep -c "git@github.com:$GH/health-campaign-config\"" $F
grep -c 'git@github.com:egovernments/health-campaign-config"' $F
```

Optional, MDMS: `egov-mdms-service` reads master data from `egovernments/health-campaign-mdms` (branch `DEMO`). Change it only if you forked that repository. Leave as they are: `audit-service` (`egovernments/configs`, branch `UNIFIED-DEV`) and the `https://raw.githubusercontent.com/egovernments/...` links in `persist-yml-path`.

Common mistakes

* Using the HTTPS address. git-sync uses SSH, so keep the `git@github.com:` form.
* Adding `.git` or a trailing `/`, or changing the branch. Keep `health-campaign-config` and `DEMO` exactly.
* Changing only persister, indexer and pdf-service. All 8 must point to your fork.
* Editing `egov-demo-azure.yaml` instead of `egov-demo.yaml`.

##### 2. Filestore (S3)

* Under the top-level `egov-filestore:` key, set `fixed-bucketname` to your S3 bucket name. The file has an example bucket name that is not yours.
* Open `health-campaign-devops/config-as-code/environments/egov-demo-secrets.yaml`. Under `cluster-configs.secrets.egov-filestore`, set `aws-key` and `aws-secret-key` to an IAM user that can access the filestore bucket.

##### 3. Malware alert e-mail

Under `egov-malware-detection`, set `mail-alert-recipients` to your team's address.

##### 4. Leave the placeholders at the top alone

`<domain_name>`, `<db_host_name>` and `<db_name>` are filled in by the workflow from `input.yaml` and the Terraform output.

##### 5. Commit, but don't push yet

```
git diff
git add config-as-code/environments/egov-demo.yaml
git commit -m "Point git-sync to my health-campaign-config fork"
```

Push together with the other changes in Trigger Installation: every push to `release-githubactions` starts the install.

<figure><img src="../../.gitbook/assets/image (220).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (221).png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
**Done when:** The `grep -c` check prints 8 and 0, the filestore bucket and keys are set, and the change is committed locally (not pushed).
{% endhint %}
{% endstep %}

{% step %}
### Configure Infrastructure-as-code

Open `health-campaign-devops/infra-as-code/terraform/sample-aws/input.yaml` on the `release-githubactions` branch. The workflow copies these values into the Terraform and environment files, so edit only `input.yaml`.

| Key                           | What it is                          | Rules                                                                | Example               |
| ----------------------------- | ----------------------------------- | -------------------------------------------------------------------- | --------------------- |
| `cluster_name`                | Name of the EKS cluster             | Lowercase letters, numbers and hyphens                               | `hcm-demo`            |
| `db_name`                     | PostgreSQL database name            | Letters and numbers only                                             | `hcmdemodb`           |
| `db_username`                 | Database admin user                 | Letters and numbers only                                             | `hcmdemoadmin`        |
| `domain_name`                 | The address DIGIT will be served on | A domain or subdomain you can add DNS records for                    | `hcm.<your-domain>`   |
| `terraform_state_bucket_name` | S3 bucket for the Terraform state   | Globally unique S3 bucket name (lowercase letters, numbers, hyphens) | `hcm-demo-tfstate-01` |

{% hint style="info" %}
**Note:**

* The AWS workflow passes the DB password `demo123456` to Terraform (`-var db_password=demo123456` in `.github/workflows/create_cluster.yaml`), and the secrets file uses the same value. If you change it, change it in both places.
* Don't change these values after the first install: Terraform would create a second set of resources instead of updating the first.
{% endhint %}

{% hint style="info" %}
**Done when:** Every value in `input.yaml` is your own.
{% endhint %}

<figure><img src="../../.gitbook/assets/Screenshot from 2025-02-13 11-52-20.png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Configure HCM Version&#x20;

git-sync clones the config and MDMS repositories over SSH. You need a key pair: the private key goes into the secrets file; the public key goes to GitHub.

##### Generate the key

```
ssh-keygen -t rsa -b 4096 -m PEM -N "" -C "hcm-git-sync" -f private_key.pem
mv private_key.pem.pub ssh_public_key
```

Run this outside the repository folder (for example in `~/.ssh`). Use 4096 bits: GitHub rejects RSA keys shorter than 3072 bits ("Key is too short"). Don't use an online key generator for a real key.

##### Put the private key in the secrets file

Open `health-campaign-devops/config-as-code/environments/egov-demo-secrets.yaml`. Under `cluster-configs.secrets.git-sync`, put the private key under `ssh: |`, replacing everything from the BEGIN line to the END line. Indent every line by the same 16 spaces and keep `known-hosts` as it is:

```
        git-sync:
            ssh: |
                -----BEGIN RSA PRIVATE KEY-----
                MIIJKQIBAAKCAgEA...
                ...
                -----END RSA PRIVATE KEY-----

            known-hosts: github.com ssh-rsa AAAA...
```

The `ssh-rsa ...` line from `ssh_public_key` does not go here. To copy the key already indented, run:

```
sed 's/^/                /' private_key.pem | pbcopy
```

Check the indentation before you commit. Editors often auto-indent the first pasted line, so the BEGIN line ends up deeper than the rest:

```
grep -nE "^ *-----(BEGIN|END) RSA" health-campaign-devops/config-as-code/environments/egov-demo-secrets.yaml | cat -et
```

Both lines must start with exactly 16 spaces. If the BEGIN line has more, delete the extra spaces.

##### Copy the public key to GitHub

1. Copy it: `pbcopy < ssh_public_key` (or `cat ssh_public_key` and copy the single `ssh-rsa` line).
2. On GitHub, click your profile picture → Settings (account settings, not repository settings) → SSH and GPG keys → New SSH key.
3. Enter a Title, choose Authentication Key, paste the key and click Add SSH key.

Check it:

```
ssh -i private_key.pem -o IdentitiesOnly=yes -T git@github.com
```

You should see `Hi <your-github-account>! You've successfully authenticated...`

{% hint style="info" %}
Keep the private key private

* A fork of a public repository is public. If you commit the secrets file with a real private key and push it, anyone can read the key. Use a private copy of the repository, or add the public key to a separate GitHub user with read-only access, not your personal account.
* If a private key was ever pushed to a public repository, delete its public key from GitHub → SSH and GPG keys straight away and make a new pair.
* Don't commit `private_key.pem` or `ssh_public_key`.
{% endhint %}

##### Check git-sync on the cluster (after the install)

git-sync runs as an init container called `git-sync` in egov-persister, egov-indexer, pdf-service, report, egov-searcher, egov-data-uploader, dashboard-analytics, dashboard-ingest, egov-mdms-service and audit-service. If it cannot clone, those pods stay in `Init:0/1` or `Init:CrashLoopBackOff`.

```
kubectl get pods -n egov | grep Init
kubectl logs -n egov <pod-name> -c git-sync --tail=20
```

<table><thead><tr><th width="305.6953125">git-sync log says</th><th>Fix</th></tr></thead><tbody><tr><td><code>Permission denied (publickey)</code> or <code>Could not read from remote repository</code></td><td>Add the public key to GitHub (above) and check it with <code>ssh -T</code>. Then restart the pods; you don't need to reinstall: <code>kubectl delete pod -n egov &#x3C;pod-name></code></td></tr><tr><td><code>Repository not found</code> or a branch error</td><td>The git-sync URL or branch in the env file is wrong (step 5). Fix it, commit and push to redeploy</td></tr><tr><td><code>invalid format</code> / <code>error in libcrypto</code></td><td>The key in the secrets file is malformed or badly indented. Fix it, commit and push to redeploy</td></tr></tbody></table>

When git-sync works, the pods move from `Init` to `Running`, and `kubectl get pods -n egov | grep Init` prints nothing.

<details>

<summary><strong>Troubleshooting</strong></summary>

<table><thead><tr><th width="245.0390625">Problem</th><th>Cause and fix</th></tr></thead><tbody><tr><td>GitHub says "Key is too short"</td><td>The key is 2048-bit. Generate a 4096-bit key with the command above and replace it in the secrets file too.</td></tr><tr><td><code>Permission denied (publickey)</code> or <code>Could not read from remote repository</code> in git-sync logs</td><td>The public key is not on GitHub, or the secrets file has a different key. Compare <code>ssh-keygen -l -f ssh_public_key</code> with <code>ssh-keygen -y -f private_key.pem | ssh-keygen -l -f -</code>.</td></tr><tr><td><code>invalid format</code> or <code>error in libcrypto</code></td><td>The public key was pasted under <code>ssh: |</code>, or the key lines are not all indented by the same amount.</td></tr></tbody></table>

<br>

</details>

{% hint style="info" %}
**Done when:** `ssh -T git@github.com` with the key greets your account, the private key is in the secrets file, and the key files are outside the repository.
{% endhint %}

<figure><img src="../../.gitbook/assets/image (149).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Trigger Installation&#x20;

The install starts when you push to `release-githubactions` (or `master`); see `on: push: branches:` in `.github/workflows/create_cluster.yaml`.

##### Check before you push

* The four AWS secrets are added (step 3) and Actions is enabled (step 4).
* All 8 git-sync `repo` lines in `egov-demo.yaml` point to your config fork, and the filestore bucket and keys are set (step 5).
* `input.yaml` has your own values (step 6).
* The private key is in `egov-demo-secrets.yaml`, its public key is on GitHub, and the key files are not in the repository folder (step 7).

##### Push

```
git status
git add config-as-code/environments/egov-demo.yaml config-as-code/environments/egov-demo-secrets.yaml infra-as-code/terraform/sample-aws/input.yaml
git commit -m "AWS install configuration"
git push origin release-githubactions
```

Add files by name, not with `git add .`, so key files are not committed by mistake.

##### Watch the run

Open the Actions tab of your fork and click the newest DIGITCluster workflow run. Its jobs run in this order:

<table><thead><tr><th width="218.69921875">Job</th><th>What it does</th></tr></thead><tbody><tr><td>Input_validation</td><td>Reads <code>input.yaml</code> and fills it into the Terraform and environment files</td></tr><tr><td>Terraform_Infra_Creation</td><td>Creates the state bucket, VPC, EKS and RDS</td></tr><tr><td>DIGIT-deployment</td><td>Deploys the DIGIT services; the last step prints the load balancer address</td></tr></tbody></table>

<details>

<summary><strong>Troubleshooting: when the run fails</strong></summary>

<table><thead><tr><th width="318.92578125">Failed job / step</th><th>Likely cause</th></tr></thead><tbody><tr><td>Input_validation → Convert YAML to ENV</td><td>A wrong path in a <code>yaml-file:</code> line, or invalid YAML in <code>input.yaml</code>.</td></tr><tr><td>Any AWS step: <code>InvalidClientTokenId</code> or <code>SignatureDoesNotMatch</code></td><td>An AWS key secret is missing or wrong (step 3).</td></tr><tr><td>Terraform: <code>AccessDenied</code> / <code>UnauthorizedOperation</code></td><td>The IAM user lacks the permissions it needs (step 1).</td></tr><tr><td>Terraform: <code>BucketAlreadyExists</code></td><td>The <code>terraform_state_bucket_name</code> is taken. Choose another name.</td></tr><tr><td>Pods stuck in <code>Init</code> after deployment</td><td>git-sync cannot clone: check the key and the public key on GitHub (step 7).</td></tr></tbody></table>

To retry after a fix, commit the fix and push again, or use Re-run jobs if only a secret changed.

</details>

{% hint style="info" %}
**Done when:** All jobs are green, and the last step prints the load balancer address.
{% endhint %}
{% endstep %}

{% step %}
### Configure Domain Name

Connect to the Kubernetes cluster from your local machine using the command below:

```
aws eks update-kubeconfig --region <AWS_REGION> --name <cluster_name>
```

Get the CNAME of the nginx-ingress-controller (it runs in the `default` namespace; the DIGIT services run in `egov`). The last step of the workflow also prints it.

```
kubectl get svc nginx-ingress-controller -n default -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

The output will be something like this:

```
ae210873da6ff4c03bde2ad22e18fe04-233d3411.ap-south-1.elb.amazonaws.com
```

Add the displayed CNAME to your domain provider against your domain name. e.g. GoDaddy domain provider

{% hint style="info" %}
**Done when:** Your domain resolves to the load balancer and the site opens.
{% endhint %}
{% endstep %}

{% step %}
### Create Service Secrets

Terminal (kubectl)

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

<summary>Troubleshooting: pods still failing after the install</summary>

| Pods / log                                                                                                                                 | Cause                                    | Fix                                                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| persister, indexer, pdf-service, dashboard-\* in `Init:CrashLoopBackOff`; git-sync log: `Could not read from remote repository`            | The git-sync public key is not on GitHub | Add it (step 7); test with `ssh -i <private key> -o IdentitiesOnly=yes -T git@github.com`; then `kubectl delete pod -l app=<name> -n egov`        |
| egov-enc-service (`JSONObject["tenant"] not found`), egov-user, individual, workflow, inbox (`Error occurred while fetching MDMS Configs`) | MDMS has no data yet                     | Load the seed data (Setup system data), then restart egov-enc-service first and the others after it                                               |
| Many pods `ErrImagePull`; events: `429 Too Many Requests`                                                                                  | Anonymous Docker Hub pull limit          | Create `docker-registry-secret` (above), or wait for the limit to reset. Don't delete all pods at once; restart only the deployments that need it |
| Pods `Pending`; events: `Insufficient memory`                                                                                              | The nodes are full                       | Add a node or use a larger VM size in the node pool                                                                                               |

</details>

{% hint style="info" %}
**Done when:** `kubectl get pods -n egov | grep -v Running` shows nothing left in `CreateContainerConfigError` or `ImagePullBackOff`, and both `project-factory` pods are `1/1 Running`.
{% endhint %}
{% endstep %}
{% endstepper %}

### Update an existing cluster

* zuul is no longer installed (all traffic goes through gateway). A zuul deployment from an earlier install keeps running until you remove it: `helm uninstall zuul -n egov`.
* url-shortening no longer has a public route. Other services still reach it inside the cluster.
* clamav now uses the cluster's default storage class (gp3) instead of gp2. A StatefulSet's storage class can't be changed in place, so on a cluster where clamav already runs, run this once before the redeploy (it keeps the pod and its disk):

```
kubectl delete statefulset clamav -n security --cascade=orphan
```
