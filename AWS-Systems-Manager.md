### Instance Profile
To manage an EC2 instance via Systems Manager, the EC2 instance should be associated with an Instance Profile that allow Systems Manager Agent (SSM Agent) to perform various actions. Instance Profile is a container for an IAM role and a mechanism to associate that role with an EC2 instance. AWS managed permission policies must be attached to the role - AmazonSSMManagedInstanceCore, AmazonSSMPatchAssociation, CloudWatchAgentServerPolicy. An EC2 instance with such a configuration is registered with Systems Manager and is known as a Managed Instance.
Additionally, to allow Session Manager to launch remote session, an inline policy that enables encrypted session channel must be attached to the role. Please see [here](https://docs.aws.amazon.com/systems-manager/latest/userguide/getting-started-add-permissions-to-existing-profile.html)

### Fleet Manager
View and perform actions on Managed Instances. 
- View application inventory
- Start remote session
- View performance counters
  This only works after Session Manager has been configured to encrypt session channel. Provides following counters - CPU Utilization, Disk I/O, Network I/O and Memory utilization
- View file system details
- View & create users and groups
- View SSM Document associations
- View Patches applied
- View Configuration compliance

### Session Manager
Session Manager enables users to launch remote session on Managed Instances. For this to work, Session Manager must be configured to encrypt session channels using KMS key. This can be done under Preferences.

### Patch Manager
AWS native solution for automated Patch management on both Linux and Windows platforms. Run on-demand (Patch now) and on-schedule patching actions - scan/scan & install. Patch now workflow has Lifecycle hooks that allows SSM documents to be executed before or after patch installation.

### Run command
Execute SSM documents on Managed Instances without logging in or using a remote session. Allows to executed parameterized SSM documents on servers and view outputs







