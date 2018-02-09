|STEP 1:|
| ----- |

Sign in to azure account

|STEP 2:|
| ----- |

Click +, click Data+ Analytics, and then click HDInsight. 

<kbd>![first](https://github.com/N-CP/azure/blob/master/first.jpg)</kbd>

|STEP 3:|
| ----- |

In the HDInsight blade, click Custom (size, settings, apps), click Basics, and then enter the following information.

<kbd>![second](https://github.com/N-CP/azure/blob/master/second.jpg)</kbd>

* Enter Cluster Name: This name must be globally unique.

* From the Subscription drop-down, select the Azure subscription that is used for the cluster.

* Click Cluster type, and then select the type of cluster (Hadoop, Spark, etc.) you want to create. For Operating system, click Linux and then select a version. Use the default version if you don't know what to choose.

<kbd>![third](https://github.com/N-CP/azure/blob/master/third.jpg)</kbd>

* For Cluster login username and Cluster login password, provide the username and password for the admin user.

* Enter an SSH Username and if you want to have the SSH password same as the admin password you specified earlier, select the Use same password as cluster login check box. If not, provide either a PASSWORD or PUBLIC KEY, which will be used to authenticate the SSH user. Using a public key is the recommended approach. Click Selectat the bottom to save the credentials configuration.

* For Resource group, specify whether you want to create a new resource group or use an existing one.

* Specify a data center location where the cluster is created.

* Click Next.


|STEP 4:|
| ----- |

For Storage, specify whether you want Azure Storage (WASB) or Data Lake Store as your default storage. Look at the table below for more information.

<kbd>![forth](https://github.com/N-CP/azure/blob/master/forth.jpg)</kbd>

* Click Next.

|STEP 5:|
| ----- |

Click Cluster size to display information about the nodes that are used for this cluster. Set the number of worker nodes that you need for the cluster. The estimated cost of running the cluster is also shown.

* Click on worker node size and choose (click on view all) 

<kbd>![fifth](https://github.com/N-CP/azure/blob/master/fifth.jpg)</kbd>

* Also Select Head node size as above. And click next to save the node pricing configuration.

* Click Advanced settings to configure other optional settings such as using Script Actions to customize a cluster to install custom components or joining a Virtual Network. Look at the table below for more information.

<kbd>![six](https://github.com/N-CP/azure/blob/master/sixth.jpg)</kbd>

* Click Next.

|STEP 6:|
| ----  |

For Summary, verify the information you entered earlier and then click Create.

<kbd>![seventh](https://github.com/N-CP/azure/blob/master/seven.jpg)</kbd>

* Click on Create.


|STEP 7:|
| ----  |

Once the creation process completes, click the tile for the cluster from the Startboard. The cluster window provides the following information.

<kbd>![eight](https://github.com/N-CP/azure/blob/master/eight.jpg)</kbd>

