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

docker images (https://github.com/ppodgorsek/docker-robot-framework/blob/master/README.md)

## Windows Runner
### Install and configure the software needed to build/test
* git >= 2.18 (https://git-scm.com/download/win)
  * Open the Windows Powershell.
  * `Invoke-WebRequest -Uri https://github.com/git-for-windows/git/releases/download/v2.27.0.windows.1/Git-2.27.0-32-bit.exe -OutFile git-installer.exe`
  * `start git-installer.exe`
  * Follow the installation wizard.
  * `rm git-installer.exe`
* Docker Desktop for Windows (https://hub.docker.com/editions/community/docker-ce-desktop-windows/)
  * Open the Windows Powershell.
  * `Invoke-WebRequest -Uri https://download.docker.com/win/stable/Docker%20Desktop%20Installer.exe -OutFile docker-installer.exe`
  * `start docker-installer.exe`
  * Follow the installation wizard.
  * `rm docker-installer.exe`
* nodejs version 12 
* python ( `Python 3.8.3` )
* robot framework ( `pip install` )
    > | Package                       | Version |
    > | ------------------------------|--------|
    > | pip                           |20.1.1  |
    > | PyYAML                        |5.3.1  |
    > | robotframework                |3.2.1  |
    > | robotframework-pabot          |1.8.0  |
    > | robotframework-seleniumlibrary|4.3.0  |
    > | robotremoteserver             |1.1  |
    > | selenium                      |3.141.0  |
    > | setuptools                    |41.2.0 |
    > | urllib3                       |1.25.9 |

* Internet Explorer 11 configuration   
     https://github.com/SeleniumHQ/selenium/wiki/InternetExplorerDriver#required-configuration

### Install and configure the GitHub Actions Runner
* Open the Windows PowerShell and follow https://github.com/organizations/lumada-design/settings/actions/add-new-runner **but**:
  * Do not choose to run the runner as service.
  * Do not start the runner.

### Change the local execution policy to allow the GitHub Actions Runner to run shell scripts
* Open the Windows PowerShell as an Administrator.
* `Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope LocalMachine  -ErrorAction Continue`

### Automatically sign-in the "uikit" user at startup
* Press the `Win + R` keys to open the Run dialog box, type `control userpasswords2` into Run, and click OK to open advanced User Accounts.
* Make sure "Users must enter a user name and password to use this computer" box is checked.
* Select the "uikit" user.
* Uncheck the "Users must enter a user name and password to use this computer box" and click OK.
* Make sure the User name is "uikit", enter the password of the "uikit" account, confirm it and click OK.
<img width="472" src="https://user-images.githubusercontent.com/209365/84682534-ac759e80-af2d-11ea-87f3-001c0702988d.png">


### Setup the GitHub Actions Runner to start at logon
* Open the Task Scheduler:
  * Press the `Win + R` keys to open the Run dialog box, type `taskschd.msc` into Run, and click OK.
* Select Action -> Create a Basic Task.
<img width="317" src="https://user-images.githubusercontent.com/209365/84682570-be574180-af2d-11ea-86ca-2792640777ca.png">

* Name the task "GitHub Actions Runner" and click Next.
* For "When do you want the task to start?" select "When I log on" and click Next.
* For "What action do you want the task to perform?" select "Start a program" and click Next.
* For "Program/script" enter `C:\actions-runner\run.cmd` (or browse to where the GitHub Actions Runner is installed and select the `run.cmd` file) and click Next.
* Confirm the task settings and click Finish.
<img width="703" src="https://user-images.githubusercontent.com/209365/84682628-d202a800-af2d-11ea-837c-6f20636ed416.png">

### Setup Python's http.server to start at logon
* Open the Task Scheduler:
  * Press the `Win + R` keys to open the Run dialog box, type `taskschd.msc` into Run, and click OK.
* Select Action -> Create a Basic Task.
* Name the task "Storybook HTTP server" and click Next.
* For "When do you want the task to start?" select "When I log on" and click Next.
* For "What action do you want the task to perform?" select "Start a program" and click Next.
* For "Program/script" enter `"C:\Program Files\Python38\python.exe"` (or browse to where the Python 3 is installed and select the `python.exe` file).
* For "Add arguments" enter `-m http.server 9002 --directory C:\actions-runner\_work\hv-uikit-react\hv-uikit-react\dist\`.
* Click Next.
* Confirm the task settings and click Finish.

### Machine optimizations

#### Disable unneeded tasks
* Open the Task Scheduler
  * Press the `Win + R` keys to open the Run dialog box, type `taskschd.msc` into Run, and click OK.
* Select the local "Task Scheduler Library"
* Select all unneeded tasks (like Microsoft OneDrive and Google Update), right click and select Disable.
<img width="692" src="https://user-images.githubusercontent.com/209365/84682670-e2b31e00-af2d-11ea-85f3-7fc4a5c0161e.png">


#### Disable unneeded startup apps
* Open the Task Manager's Startup tab
  * Press the `Win + R` keys to open the Run dialog box, type `Taskmgr.exe /7 /startup` into Run, and click OK.
* Select each unneeded app (like Microsoft OneDrive), right click and select Disable.
<img width="745" src="https://user-images.githubusercontent.com/209365/84682455-9071fd00-af2d-11ea-90fa-f14606a55ae3.png">


#### Empty the "Recycle Bin"

### Run the GitHub Actions Runner
* Restart the machine and wait... it should come up as Idle in the GitHub's registered self-hosted runners list.
