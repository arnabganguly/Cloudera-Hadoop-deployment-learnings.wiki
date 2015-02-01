**Welcome to the Cloudera-Hadoop-deployment-learnings wiki!**

Cloudera Hadoop 5.2.1 was deployed on an AWS cluster for a customer in the financial space. The IT security landscape was in complete lockdown given the regulatory requirements of this customer and hence installation on the AWS cluster proved to be exceedingly difficult. 

1. AWS credentials were not provided
2. AWS EC2 PEM keys were not provided
2. EC2 instances went through a hardening process which resulted in multiple partitions on the RHEL instances.
3. Some partitions were backed up by separate EBS backed storage to protect log files from loss in ephemeral storage.
4. Root access to EC2 was not provided although SUDO access to root was provided.
5. If was not possible for us to use Cloudera Director as the AWS credentials were unavailable.
6. All ports in EC2 instances in the cluster were closed by default and the expectation was to specifically call out the ports that were to be opened and the location where the ports would be accessed.
7.    


 