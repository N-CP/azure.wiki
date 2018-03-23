## Steps to create windows virtual machine on Azure portal

**Step1**: Login to Azure account at https://portal.azure.com

<kbd>![azurevm1](https://github.com/N-CP/azure/blob/master/azurevm1.jpg)</kbd>

* Once you logged in you will get following Dashboard

<kbd>![azurevm2](https://github.com/N-CP/azure/blob/master/azurevm2.jpg)</kbd>

**Step2**: Create windows virtual machine as follows

1.	Click Create a resource in the upper left-hand corner of the Azure portal.

2.	Select Compute, and then select Windows Server 2016 Datacenter.

<kbd>![azurevm3](https://github.com/N-CP/azure/blob/master/azurevm3.jpg)</kbd>

3.	Once you select that you will get following window. Fill the information as follow to create virtual machine.

<kbd>![azurevm4](https://github.com/N-CP/azure/blob/master/azurevm4.jpg)</kbd>

4. Click on OK and move towards next step for choose size for your virtual machine

<kbd>![azurevm5](https://github.com/N-CP/azure/blob/master/azurevm5.jpg)</kbd>

5. Select the size for your virtual machine and move towards the setting to configure your virtual machine. Fill the appropriate options.

6.Create new availability set as follow and click ok.

<kbd>![azurevm6](https://github.com/N-CP/azure/blob/master/azurevm6.jpg)</kbd>

7.Now select virtual network as follows and click ok

<kbd>![azurevm7](https://github.com/N-CP/azure/blob/master/azurevm7.jpg)</kbd>

8.Select storage for virtual machine as follows and click ok.

<kbd>![azurevm8](https://github.com/N-CP/azure/blob/master/azurevm8.jpg)</kbd>

9.Now click ok and move towards the summary and click on create to create your virtual machine

<kbd>![azurevm9](https://github.com/N-CP/azure/blob/master/azurevm9.jpg)</kbd>

10.Once you done with the setup, Your virtual  machine is created and it is resides in "**All resources**" option at left hand side window .

<kbd>![azurevm10](https://github.com/N-CP/azure/blob/master/azurevm10.jpg)</kbd>

**Step3**:Now connect your virtual machine to local windows system as follow

* Click on start menu and search “**mstsc**”. You will get following window

<kbd>![azurevm11](https://github.com/N-CP/azure/blob/master/azurevm11.jpg)</kbd>

* Copy the public Ip of your vm and paste and click on “**connect**”.It will ask for security. Give the credentials of your VM  and click on “**OK**”

<kbd>![azurevm12](https://github.com/N-CP/azure/blob/master/azurevm12.jpg)</kbd>

* It will give following window for remote desktop connections. Click “**Yes**”

<kbd>![azurevm13](https://github.com/N-CP/azure/blob/master/azurevm13.jpg)</kbd>

* Now you are able to connect your VM to local Windows Machine

<kbd>![azurevm14](https://github.com/N-CP/azure/blob/master/azurevm14.jpg)</kbd>







