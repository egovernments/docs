# Install Using GitHub Actions in AWS

Overview

This guide provides step-by-step instructions for installing DIGIT using GitHub Actions in an AWS environment.

## **Pre-requisites**

* Github account - [signup](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github)
* Kubectl installed in the system - [installation guide](https://kubernetes.io/docs/tasks/tools/)
* AWS account - [signup](https://aws.amazon.com/free/?gclid=Cj0KCQjwn7mwBhCiARIsAGoxjaLfY6V0mjFrYwFv5BNgVmeyZOkZ-zwIHDVgMxNW7oIyVsOzWY04WYoaAv8GEALw_wcB\&trk=09863622-0e2a-4080-9bba-12d378e294ba\&sc_channel=ps\&ef_id=Cj0KCQjwn7mwBhCiARIsAGoxjaLfY6V0mjFrYwFv5BNgVmeyZOkZ-zwIHDVgMxNW7oIyVsOzWY04WYoaAv8GEALw_wcB:G:s\&s_kwcid=AL!4422!3!453325185022!e!!g!!aws%20sign%20up!10712784862!111477280531\&all-free-tier.sort-by=item.additionalFields.SortRank\&all-free-tier.sort-order=asc\&awsf.Free%20Tier%20Types=*all\&awsf.Free%20Tier%20Categories=*all)
* Install AWS CLI locally - [installation guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
* Postman - [installation guide](https://learning.postman.com/docs/getting-started/installation/installation-and-updates/) and [import data guide](https://learning.postman.com/docs/getting-started/importing-and-exporting/importing-data/)
* A domain host - (like go daddy to configure you server to a domain)

## **Install**

* Prepare AWS IAM User
* Create an IAM User in your AWS account - [official document](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html)
* Generate ACCESS\_KEY and SECRET\_KEY for the IAM user - [AWS document](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html)
* Assign administrator access to the IAM user for necessary permissions.
*   **Set up the AWS profile locally by running the following commands:**

    * aws configure --profile {profilename}
    * fill in the key values as they are prompted&#x20;
      * AWS\_ACCESS\_KEY\_ID: \<GENERATED\_ACCESS\_KEY>
      * AWS\_SECRET\_ACCESS\_KEY: \<GENERATED\_SECRET\_KEY>
      * AWS\_DEFAULT\_REGION: ap-south-1
    * export AWS\_PROFILE={profilename}

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>Note :: AWS Account should have S3 Bucket access to make Filestore service to work</p></div>



## **Fork the GitHub Repositories**

* **Fork** the following repositories with all the branches into your organisation account on [GitHub](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo):&#x20;
  * [Health-campaign-devops](https://github.com/egovernments/health-campaign-devops)
  * [configs](https://github.com/egovernments/health-campaign-config)
  * [~~Master data~~](https://github.com/egovernments/health-campaign-mdms) ~~(~~We dont need master data repo, since we use mdms-v2 by default with data seeded)

Uncheck the copy, the master only box, as shown below:

<div><figure><img src="../../.gitbook/assets/Screenshot 2024-08-01 at 4.53.01 PM (1).png" alt=""><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/Screenshot 2024-08-01 at 4.54.18 PM.png" alt=""><figcaption></figcaption></figure></div>

## Adding AWS Keys to the Repository

* &#x20;**Go to the forked health-campaign-devops repository:**

<div align="left"><figure><img src="../../.gitbook/assets/setting and secrets.png" alt="" width="375"><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/Screenshot 2024-08-01 at 5.01.26 PM.png" alt="" width="375"><figcaption></figcaption></figure></div>

* Navigate to the repository settings.
* Go to Secrets and Variables.
* Click on the actions options below secrets and variables.
* On the new page, choose the new repository secret option in repository secrets and add the following keys mentioned below:
  * AWS\_ACCESS\_KEY\_ID: \<GENERATED\_ACCESS\_KEY>
  * AWS\_SECRET\_ACCESS\_KEY: \<GENERATED\_SECRET\_KEY>
  * AWS\_DEFAULT\_REGION: ap-south-1
  * AWS\_REGION: ap-south-1

## Changes to be Made in the Repository

* Navigate to the **release-githubactions** branch in the forked DevOps repository.
* **Enable GitHub Actions.**
  * Click on **Actions,** then click on "**I understand my workflows, go ahead and enable them":**

<div><figure><img src="../../.gitbook/assets/Screenshot 2024-08-01 at 4.55.18 PM.png" alt=""><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/Screenshot 2024-08-01 at 4.55.53 PM.png" alt=""><figcaption></figcaption></figure></div>

### How to Edit the GitHub Files

* The following steps can be done either directly in the browser or the local system if you are familiar with git usage.
* Before following any of the steps switch to the **release-githubactions** branch.

1. Steps to edit the git repository in the browser - [Git guide](https://docs.github.com/en/codespaces/the-githubdev-web-based-editor#opening-the-githubdev-editor)
2. Steps to edit in the local system if you are familiar with Git basics:
   1. Git clone {forked DevOps repolink}
   2. Follow the below steps and make changes
   3. Then commit and push to the **release-githubactions** branch
   4. **NOTE:** Complete all changes at once then commit and push the code to remote to trigger the installation.

### Replace the Master and Configuration Repositories

* **Note:** Make these repository/branch changes before installation; making changes to the configuration repository link in the DevOps repository after installation without understanding what impact they may have will lead to failure in the application functionality.
* Navigate to egov-demo.yaml (**config-as-code/environments/egov-demo.yaml**).
* Under the **egov-persister:** change the **gitsync** link of the **health-campaign-config** repository to the forked config repository and the branch to **DEMO.**
* Under the **egov-indexer:** change the gitsync link of the **health-campaign-config** repository to the forked config repository and the branch to **DEMO.**

<figure><img src="../../.gitbook/assets/Screenshot 2024-08-01 at 2.21.31 PM.png" alt=""><figcaption></figcaption></figure>

### Configure infrastructure-as-code

* Navigate to infra-as-code/terraform/sample-aws.
* Open input.yaml and enter details such as **domain\_name**, **cluster\_name**, **bucket\_name**, and **db\_name**.

### Configure HCM Chart Version

* Navigate to file `deploy-as-code/deployer/digit_installer.go`
* Search for `health-demo` in the file and check for health-demo-vX.X
* Change the version to v1.6 -> `health-demo-v1.6`&#x20;

<figure><img src="../../.gitbook/assets/Screenshot from 2024-11-22 11-26-17.png" alt=""><figcaption></figcaption></figure>

### Enable PGR Module

* Navigate to the file `deploy-as-code/deployer/digit_installer.go`&#x20;
* Search for `m_health` , and add this below this line `selectedMod = append(selectedMod, "m_pgr")`&#x20;

<figure><img src="../../.gitbook/assets/Screenshot from 2024-08-23 16-07-12.png" alt=""><figcaption></figcaption></figure>

### Configure application secrets

* Generate SSH key pair.
* How to Generate SSH Key Pair - choose one of the following methods to generate an SSH key pair:&#x20;
  * **Method a:** Use an online website. (Note: This is not recommended for production setups, only for demo purposes): [https://8gwifi.org/sshfunctions.jsp](https://8gwifi.org/sshfunctions.jsp)&#x20;
  * **Method b:** Use OpenSSL commands:&#x20;
    * `openssl genpkey -algorithm RSA -out private_key.pem`&#x20;
    * `ssh-keygen -y -f private_key.pem > ssh_public_key`
    * To view the key run the commands or use any text editor to open the files
      * `vi private_key.pem`
      * `vi ssh_public_key`
* Once generated Navigate to config-as-code/environments
* Open egov-demo-secrets.yaml
* Search for `PRIVATE KEY` and replace from `-----BEGIN RSA PRIVATE KEY-----` to `-----BEGIN RSA PRIVATE KEY-----` with private\_key generated (**note**: please make sure the private key is indented as given)&#x20;
* Add the public\_key to your GitHub account - [Git guide](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

## Finalise Installation

* Once all details are entered, push these changes to the remote GitHub repository. Open the Actions tab in your GitHub account to view the workflow. You should see that the workflow has started, and the pipelines are completed successfully.

## Configure domain name

* Connect to the Kubernetes cluster, from your local machine by using the following command:

```
aws eks update-kubeconfig --region ap-south-1 --name $CLUSTER_NAME
```

* Get the CNAME of the _nginx-ingress-controller_

```shell
kubectl get svc nginx-ingress-controller -n egov -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

*   The output of this will be something like this:&#x20;

    &#x20;[ae210873da6ff4c03bde2ad22e18fe04-233d3411.ap-south-1.elb.amazonaws.com](http://ae210873da6ff4c03bde2ad22e18fe04-233d3411.ap-south-1.elb.amazonaws.com/)<br>
* Add the displayed CNAME to your domain provider against your domain name. e.g. GoDaddy domain provider - [https://www.godaddy.com/en-in/help/add-a-cname-record-19236](https://www.godaddy.com/en-in/help/add-a-cname-record-19236)

### To Enable Filestore Service

After connecting to Kubernetes cluster , edit the deployment of FileStore service using the following command:

```
export KUBE_EDITOR='code --wait'
kubectl edit deployment egov-filestore -n egov
```

The deployment.yaml for Filestore Service  will open in VS Code , add the aws key and secret key provided to you in the way shown below:

<figure><img src="../../.gitbook/assets/image (146).png" alt=""><figcaption></figcaption></figure>

Close the deployment.yaml file opened in your VS Code editor and the deployment will be updated.
