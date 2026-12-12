# RoboShop Project Automation Using Shell Scripting

This section covers automating RoboShop microservices infrastructure and maintenance tasks using Bash scripting and AWS CLI.

## AWS EC2 Instance and Route 53 Automation

### Create EC2 Instances Using Shell Scripting

We can automate EC2 instance creation and Route 53 DNS record updates using AWS CLI commands.

**EC2 instance requirements:**

- AMI ID
- Security Group ID
- Key Pair
- Instance Type
- Storage

Example instance configuration:

```bash
AMI_ID="ami-xxxxxxxx"
SG_ID="sg-xxxxxxxx"
KEY_NAME="my-key"
INSTANCE_TYPE="t3.micro"
STORAGE="20"
```

### IAM User Creation for AWS CLI

Create an IAM user:

1. Open AWS Console → IAM → Users.
2. Create a user with a username.
3. Select **Attach policies directly**.
4. Select the required permissions policy.
5. Create the user.

For learning purposes, `AdministratorAccess` provides full access, but for actual projects, use only the permissions required by the scripts.

**Create Access Key:**

1. Select the IAM username.
2. Open Security Credentials.
3. Select Create Access Key.
4. Choose CLI (Command Line Interface).
5. Create the access key.
6. Download the CSV file and store it securely.

### Configure AWS CLI

```bash
aws configure
```

Provide the following details:

- AWS Access Key ID
- AWS Secret Access Key
- Default region
- Default output format

Check AWS CLI authentication:

```bash
aws s3 ls
```

No output can be normal if there are no S3 buckets. An error may indicate missing permissions, incorrect credentials, or another configuration issue.

**Security:** Never upload AWS access keys, secret keys, or downloaded credential CSV files to GitHub.

### EC2 Instance Creation Workflow

1. Create an EC2 instance.
2. Get the instance ID.
3. Get the private IP or public IP using the instance ID.
4. Update the corresponding Route 53 record.

For example:

- If the instance is `frontend`, use its public IP.
- For other internal services, use their private IP addresses.

### Create an EC2 Instance and Get Instance ID

```bash
aws ec2 run-instances \
    --image-id ami_id \
    --instance-type t3.micro \
    --security-group-ids sg_id \
    --key-name key_name \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=Test}]' \
    --query 'Instances[0].InstanceId' \
    --output text
```

### Get Private IP While Creating an Instance

```bash
aws ec2 run-instances \
    --image-id ami_id \
    --instance-type t3.micro \
    --security-group-ids sg_id \
    --key-name key_name \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=Test}]' \
    --query 'Instances[0].PrivateIpAddress' \
    --output text
```

### Get Public IP Using Instance ID

```bash
aws ec2 describe-instances \
    --instance-ids i_id \
    --query 'Reservations[0].Instances[0].PublicIpAddress' \
    --output text
```

### Get Private IP Using Instance ID

```bash
aws ec2 describe-instances \
    --instance-ids i_id \
    --query 'Reservations[0].Instances[0].PrivateIpAddress' \
    --output text
```

**Important workflow:**

1. Get the instance ID.
2. Use the instance ID to retrieve the public or private IP address.

### Dynamic Instance Creation

In RoboShop, we have multiple microservices (around 11 instances). Instead of creating each instance manually, we can create instances dynamically using shell scripting.

Workflow:

1. Create an instance and capture its instance ID.
2. Get its private IP or public IP.
3. Check the instance/service name.
4. If the instance is `frontend`, select the public IP.
5. Otherwise, select the private IP.
6. Update the corresponding Route 53 record.

Example logic:

```bash
if [ "$INSTANCE" == "frontend" ]; then
    IP=$(aws ec2 describe-instances \
        --instance-ids "$INSTANCE_ID" \
        --query 'Reservations[0].Instances[0].PublicIpAddress' \
        --output text)
else
    IP=$(aws ec2 describe-instances \
        --instance-ids "$INSTANCE_ID" \
        --query 'Reservations[0].Instances[0].PrivateIpAddress' \
        --output text)
fi
```

### Update Route 53 Records

AWS CLI command to create or update a DNS record:

```bash
aws route53 change-resource-record-sets \
    --hosted-zone-id Z_id \
    --change-batch '
    {
        "Comment": "Updating record set",
        "Changes": [{
            "Action": "UPSERT",
            "ResourceRecordSet": {
                "Name": "'$RECORD_NAME'",
                "Type": "A",
                "TTL": 1,
                "ResourceRecords": [{
                    "Value": "'$IP'"
                }]
            }
        }]
    }'
```

- `--hosted-zone-id` – Route 53 hosted zone ID.
- `UPSERT` – Creates the record if it does not exist or updates it if it already exists.
- `Name` – DNS record name.
- `Type` – Record type, such as A.
- `TTL` – Time to Live.
- `Value` – IP address associated with the DNS record.

Example:

```bash
RECORD_NAME="catalogue.daws86s.fun"
IP="10.0.1.10"
```

## SED Editor

`sed` stands for Stream Editor.

It is a non-interactive editor used to modify text in files or command output.

Common operations:

1. Create or insert a line.
2. Update or replace a line.
3. Delete a line.

### Insert Before the First Line

```bash
sed -i '1i Hello' <file-name>
```

`-i` – Modifies the file directly.

Without `-i`, the modified output is displayed without changing the original file.

```bash
sed '1i Hello SED' <file-name>
```

### Insert After the First Line

```bash
sed '1a Hello' <file-name>
```

### Delete the Second Line

```bash
sed '2d' <file-name>
```

### Delete Lines Containing a Pattern

```bash
sed '/Hello/d' <file-name>
```

### Replace the First Occurrence in Each Line

```bash
sed 's/root/ROOT/' <file-name>
```

### Replace All Occurrences in Each Line

```bash
sed 's/root/ROOT/g' <file-name>
```

### Replace the Third Line

```bash
sed '3c Hello change' <file-name>
```

### Replace a Line Based on a Pattern

```bash
sed '/error/c NO-ERROR' <file-name>
```

## Idempotency

Idempotency means a script should produce the same desired result even if it is executed multiple times.

### HTTP Methods and Idempotency

- **GET** – Retrieves data and is idempotent.
- **POST** – Can create duplicate resources if executed multiple times. Additional logic may be needed to make the operation idempotent.
- **PUT / UPDATE** – Repeatedly setting a resource to the same desired state is idempotent.
- **DELETE** – Repeated deletion should leave the resource in the same desired state, although the response may differ.

### Example: Check Whether a User Exists

Before creating the RoboShop user, check whether it already exists.

- If the user exists, skip creation.
- If the user does not exist, create the user.

This prevents duplicate creation errors and makes the script idempotent.

## MongoDB Checks

### Check Whether a Collection Exists

```bash
mongosh catalogue --quiet --eval "db.getCollectionNames().includes('products')"
```

Checks whether the `products` collection exists in the `catalogue` database.

### Check Whether a Database Exists

```bash
mongosh mongodb.vijaydev.me --quiet --eval "db.getMongo().getDBNames().indexOf('catalogue')"
```

Checks whether the `catalogue` database exists on the MongoDB server.

## Set and Trap

### set -e

```bash
set -e
```

Stops the script when a command fails in situations where Bash's `errexit` behavior applies.

### set -euo pipefail

```bash
set -euo pipefail
```

- `-e` – Exit when an unhandled command failure occurs.
- `-u` – Treat unset variables as errors.
- `-o pipefail` – Makes a pipeline fail if a command within it fails.

### trap

```bash
trap 'echo "There is an error in $LINENO, Command is: $BASH_COMMAND"' ERR
```

`trap` executes a specified command when a shell event occurs. Here, it is used with the `ERR` event to display the line number and command associated with an error.

## DRY – Don't Repeat Yourself

Avoid writing the same commands repeatedly. Create reusable scripts and functions so that changes can be made in one place.

## Calling One Script From Another Script

We can execute one shell script from another script using `sh` or `source`.

### Using sh

```bash
sh <script-name>
```

- Executes the specified script in a separate process.
- Variables created inside the child script are not automatically available in the calling script.
- The child script's normal exit status does not automatically terminate the parent script.

![Calling One Script From Another](/diagrams/calling-script.png)
---

### Using source

```bash
source <script-name>
```

Or:

```bash
. <script-name>
```

- Executes the script in the current shell process.
- Variables and functions created by the sourced script are available in the calling script.
- Changes to the current shell environment can affect the calling script.
- A failure does not automatically terminate the parent script unless the shell's error-handling behavior causes it to exit.

**Difference:**

| `sh script.sh` | `source script.sh` |
|---|---|
| Runs in a separate process | Runs in the current shell |
| Child variables are not automatically available to the parent | Variables can be shared with the current shell |
| Child environment changes do not affect the parent | Environment changes can affect the parent |
| Runs the script using `sh` | Uses the current shell interpreter |

## Shipping Service Check

One of the automation tasks is to check whether the Shipping service is running before proceeding with other operations.

## Log File Cleanup

Old log files can consume disk space. We can automate the cleanup process.

Example log directory:

```bash
/var/log/roboshop-logs
```

Example log file:

```text
cart-2025-26-09.log
```

### Create a File With an Older Date

```bash
touch -d 20250801 user.log
```

Creates `user.log` and sets its modification time to the specified date.

### Find Log Files Older Than 14 Days

```bash
find <where-to-find> -name "*.log" -mtime +14
```

Example:

```bash
find /var/log/roboshop-logs -name "*.log" -mtime +14
```

Finds `.log` files older than the specified modification-time threshold.

To search the entire filesystem:

```bash
find / -name "*.log" -mtime +14
```

### Check File Storage Usage

```bash
du -sh <complete-file-path>
```

- `du` – Disk usage.
- `-s` – Displays the total size.
- `-h` – Displays the size in human-readable format.

### While Loop

```bash
while [ condition ]
do
    # Commands to be executed
done
```

### Log Cleanup Workflow

1. Check whether the source directory exists.
2. Find the required `.log` files.
3. Log the names of the files that are going to be deleted.
4. Delete the selected files.

## Backup Script

A backup script is used to find old log files, compress them, move them to a destination directory, and remove the original files after successful compression.

### Backup Script Inputs

- Source directory
- Destination directory
- Number of days (optional)

Example execution:

```bash
sh backup.sh <source-dir> <destination-dir> <days>
```

### Default Days

```bash
DAYS=${3:-14}
```

If the third argument is not provided, `DAYS` defaults to `14`.

### Backup Workflow

1. Check whether the source directory and destination directory arguments are provided.
2. Check whether the source directory exists.
3. Check whether the destination directory exists.
4. Find `.log` files older than the specified number of days.
5. Zip the selected files.
6. Move the ZIP file to the destination directory.
7. If compression is successful, delete the original files from the source directory.

**Important:** Delete the original files only after confirming that compression and moving the backup were successful.

### Low-Traffic Periods

Schedule resource-intensive maintenance tasks during low-traffic days or hours.

Example:

```text
12:00 AM – 06:00 AM
```

## Crontab

Crontab is a Linux scheduling utility used to schedule scripts and commands.

### Open Crontab Editor

```bash
crontab -e
```

### Run a Command Every Minute

```bash
* * * * * echo "Hi, I am crontab every min"
```

### View Cron Logs

```bash
sudo tail -f /var/log/cron
```

Displays cron logs in real time on systems that use `/var/log/cron`.

### Deploy and Schedule Scripts on Multiple Servers

Example scenario: We have 50 servers and want to schedule a backup script on all of them.

Workflow:

1. Clone or download the required scripts.
2. Copy the script to the target server.
3. Give execution permission.
4. Configure the crontab entry.
5. Verify script execution and logs.

### Copy a Script to `/usr/bin/`

```bash
sudo cp github_path/21-backup.sh /usr/bin/backup
```

### Give Execution Permission

```bash
sudo chmod +x /usr/bin/backup
```

### Schedule the Backup Script

```bash
* * * * * sudo backup <source_dir> <dest_dir>
```

This example runs the backup command every minute. Change the schedule to the required maintenance interval.

**Production consideration:**

A script may work on a test server but fail in production because a required package or command is missing.

Example: The backup script uses `zip`, but the production server does not have the `zip` command installed.

Therefore, scripts should check required dependencies before execution.

## Monitoring

Monitoring helps track server resource utilization.

Main resources:

- Hard Disk (HD)
- RAM
- CPU

### Disk Monitoring

```bash
df -h
```

Displays filesystem disk usage in human-readable format.

### RAM and Swap Monitoring

```bash
free
```

Displays RAM and swap memory usage.

```bash
free -h
```

Displays memory usage in human-readable format.

```bash
free -m
```

Displays memory usage in megabytes.

### CPU and Process Monitoring

```bash
top
```

Displays CPU usage, memory usage, and running processes.

Example CPU output:

```text
99.7 id
```

`id` represents CPU idle percentage, which is the percentage of time the CPU is idle.

## Send Gmail From Linux

### Installation Documentation

## Gmail Setup in Linux: [Sending Gmail from Linux](https://github.com/VijayKumar203/shell-scripting/blob/main/concepts/sending-gmail.MD)

### Check Disk Usage

```bash
df -hT | grep -v Filesystem | awk '{print $6}'
```

- `df -hT` – Displays filesystem type and disk usage.
- `grep -v Filesystem` – Excludes the header line.
- `awk '{print $6}'` – Extracts the sixth column, which represents the Use% value in the common `df -hT` output.

### Send an HTML Email Using msmtp

```bash
{
    echo "To: your_email@gmail.com"
    echo "Subject: High Disk Usage Alert"
    echo "MIME-Version: 1.0"
    echo "Content-Type: text/html; charset=UTF-8"
    echo ""
    echo "test email"
} | msmtp "your_email@gmail.com"
```

### HTML Email Template

```text
Hi TO_TEAM,

There is an ALERT_TYPE in the system IP_ADDRESS.
Please find the details below.

MESSAGE

Regards,
Monitoring Team
```

### Disk Usage Alert Automation Workflow

1. Execute `df -hT`.
2. Loop through the output lines.
3. Use `awk` to extract the partition and usage.
4. Check the usage against the configured threshold.
5. Prepare the email message body.
6. Call the email script.
7. Schedule the monitoring script using crontab.

## Shell Scripting Disadvantages

1. **Homogeneous scripting** – Shell scripting is mainly suited to Linux/Unix environments and command-line tasks.
2. **Error handling is difficult** – Handling complex errors can become challenging.
3. **Large-scale management** – Managing a large number of servers becomes difficult with scripts alone.
4. **Complexity** – Formatting, error handling, and other functionality often need to be written from scratch, making scripts harder to understand and maintain.

## Configuration Management Tools

In a multi-server environment, scripts can be maintained on a central shell server and executed on target servers.

Example:

- Shell server – Stores and manages scripts.
- Catalogue server – Target server.
- Cart server – Target server.
- Other RoboShop service servers – Target servers.

### Script Execution Workflow

1. Store scripts on the shell server.
2. Transfer the required script to the target server.
3. Execute the script on the target server.
4. Run the required commands on the target server.

Configuration management tools help address the challenges of managing scripts across many servers by providing centralized automation and configuration management.