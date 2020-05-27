The following machines were added as github action runners for the lumada-design repositories:
* **Linux**
  * `172.16.11.114` - `svdorvrh7lr01.pentaho.net` 
  * `172.16.11.115` - `svdorvrh7lr02.pentaho.net` 
  * `172.16.11.116` - `svdorvrh7lr03.pentaho.net` 
  * `172.16.11.117` - `svdorvrh7lr04.pentaho.net` 
* **Windows**
  * `172.16.11.118` - `svdorvw10wr01.pentaho.net`
  * `172.16.11.119` - `svdorvw10wr02.pentaho.net`
  * `172.16.11.120` - `svdorvw10wr03.pentaho.net`

For these systems, the github runner configuration was followed as [https://github.com/organizations/lumada-design/settings/actions/add-new-runner](https://github.com/organizations/lumada-design/settings/actions/add-new-runner)

## Linux Runner
The following software was installed in each machine:
* git (`sudo yum install git`)
* docker and added docker user with the required permissions (https://docs.docker.com/engine/install/centos/ and https://docs.docker.com/engine/install/linux-postinstall/)
* nodejs version 12 (https://linuxize.com/post/how-to-install-node-js-on-centos-7/)

Github action runner was added as service using the following tutorial https://help.github.com/en/actions/hosting-your-own-runners/configuring-the-self-hosted-runner-application-as-a-service

## Windows Runner
* git
* docker and added docker user with the required permissions
* nodejs version 12 
* python
* robot framework

Github action runner was added to run at machine startup following ... 
