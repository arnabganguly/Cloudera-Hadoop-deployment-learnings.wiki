**Welcome to the Cloudera-Hadoop-deployment-learnings wiki!**

Cloudera Hadoop 5.2.1 was deployed on an AWS cluster for a customer in the financial space. The IT security landscape was in complete lockdown given the regulatory requirements of this customer and hence installation on the AWS cluster proved to be exceedingly difficult. This is a live blog and I would update it as and when I learn more. 

1. AWS credentials were not provided
2. AWS EC2 PEM keys were not provided
2. EC2 instances went through a hardening process which resulted in multiple partitions on the RHEL instances.
3. Some partitions were backed up by separate EBS backed storage to protect log files from loss in ephemeral storage.
4. Root access to EC2 was not provided although SUDO access to root was provided.
5. If was not possible for us to use Cloudera Director as the AWS credentials were unavailable.
6. All ports in EC2 instances in the cluster were closed by default and the expectation was to specifically call out the ports that were to be opened and the location where the ports would be accessed.
   
**Issues encountered **

1. Cloudera Management Services stopped : In Cloudera Manager , Service Monitor, zookeeper  and Host Monitor were not coming up due to the lack of space in RHEL's  /var folder.  Host Monitor , Service Monitor , Zoo Keeper write in the /var/lib ( which consume the space of /var). The space was 4GB for /var. To resolve this issue another EBS disk of 50 Gb was added to /var to increase its space to 54 GB on all the 5 nodes.

2. Mapreduce Shuffle failing : While running Map reduce program , the reducers were hanging due to the port 50060 which was not opened among the data nodes . The Job trackers (which were running on Datanodes) could not l able to copy the data from other nodes at the reduce stage leading reducers to hang . To resolve this issue , 50060 port was opened among the nodes

3. Impala Daemons not started: Impala daemons were not coming up as while staring they get register themselves in Imapla StateStore server and take the meta data from Imapla Catalog server . The Port 24000 is required to open among the nodes for this communication. 

4. All ports in all EC2 instances in the AWS cluster were blocked to begin with.CDH 5.2.1 needs a minimum a certain list of ports to function and I have added all the ports we opened. "Inbound" indicated intracluster communication. This could involve ports for Mapreduce Shuffle/Sort, Impala and Hive services. "Outbound" indicates ports which allow access to services of the cluster from a WEBUI. Tasktraker WEBUI is a good example. List of ports can be found at "List of Ports" section of the wiki. 
 