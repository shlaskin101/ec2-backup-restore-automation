# Data Backup & Restore

**Technologies Used:** Python, Boto3, AWS (EC2)

## Project Overview

This project contains Python automation scripts developed during Lessons 9, 10, and 11 of TechWorld with Nana's course. The scripts automate three essential AWS EC2 storage tasks:

1. **Create daily volume snapshots (backups) of EC2 instances**
2. **Clean up older snapshots, keeping only the two most recent**
3. **Restore a volume from the latest snapshot and attach it to a specified EC2 instance**

These scripts are ideal for automating EC2 data resilience operations in DevOps workflows.

---

## Lesson 9: Automate Creating Snapshots for EC2 Volumes

### Python File: `volumebackups.py`

#### Key Concepts:

- EC2 volumes are the data disks for EC2 instances.
- Snapshots are point-in-time backups of volumes.
- We schedule backups using the `schedule` Python module.

#### Initial Script (no filter):

```python
import boto3
import schedule

ec2_client = boto3.client('ec2', region_name="us-east-2")

def create_volume_snapshots():
    volumes = ec2_client.describe_volumes()
    for volume in volumes['Volumes']:
        new_snapshot = ec2_client.create_snapshot(
            VolumeId=volume['VolumeId']
        )
        print(new_snapshot)

schedule.every(5).seconds.do(create_volume_snapshots)

while True:
    schedule.run_pending()
```

> 💡 The `schedule.every(5).seconds` was used for demonstration only. In production, replace it with `schedule.every().day.at("00:00")` or similar.

#### Filtered Script (back up only `prod` tagged volumes):

```python
volumes = ec2_client.describe_volumes(
    Filters=[
        {
            'Name': 'tag:Name',
            'Values': ['prod']
        }
    ]
)
```

---

## Lesson 10: Automate Cleanup of Old Snapshots

### Python File: `cleanup-snapshots.py`

#### Key Concepts:

- Keeping all snapshots forever is inefficient.
- Only the two most recent snapshots are kept; older ones are deleted.

#### Script:

```python
import boto3
from operator import itemgetter

ec2_client = boto3.client('ec2', region_name="us-east-2")

snapshots = ec2_client.describe_snapshots(OwnerIds=['self'])

sorted_by_date = sorted(
    snapshots['Snapshots'],
    key=itemgetter('StartTime'),
    reverse=True
)

for snap in sorted_by_date[2:]:
    response = ec2_client.delete_snapshot(
        SnapshotId=snap['SnapshotId']
    )
    print(response)
```

---

## Lesson 11: Automate Restoring EC2 Volume from Snapshot

### Python File: `restore-volume.py`

#### Key Concepts:

- The script finds the latest snapshot for a volume attached to a specified EC2 instance.
- It creates a new volume from that snapshot and attaches it to the same EC2 instance.

#### Script:

```python
import boto3
from operator import itemgetter

ec2_client = boto3.client('ec2', region_name="us-east-2")
ec2_resource = boto3.resource('ec2', region_name="us-east-2")

instance_id = "i-0a5829bf42d76a775"

volumes = ec2_client.describe_volumes(
    Filters=[
        {
            'Name': 'attachment.instance-id',
            'Values': [instance_id]
        }
    ]
)

instance_volume = volumes['Volumes'][0]

snapshots = ec2_client.describe_snapshots(
    OwnerIds=['self'],
    Filters=[
        {
            'Name': 'volume-id',
            'Values': [instance_volume['VolumeId']]
        }
    ]
)

latest_snapshot = sorted(
    snapshots['Snapshots'],
    key=itemgetter('StartTime'),
    reverse=True
)[0]

print(latest_snapshot['StartTime'])

new_volume = ec2_client.create_volume(
    SnapshotId=latest_snapshot['SnapshotId'],
    AvailabilityZone="us-east-2b",
    TagSpecifications=[
        {
            'ResourceType': 'volume',
            'Tags': [
                {
                    'Key': 'Name',
                    'Value': 'prod'
                }
            ]
        }
    ]
)

while True:
    vol = ec2_resource.Volume(new_volume['VolumeId'])
    print(vol.state)
    if vol.state == 'available':
        ec2_resource.Instance(instance_id).attach_volume(
            VolumeId=new_volume['VolumeId'],
            Device='/dev/xvdb'
        )
        break
```

---

## Final Notes from Nana

- EC2 instances automatically get volumes on creation.
- Snapshots are critical for backup, recovery, and compliance.
- Automation is key to reliability and consistency in production environments.
- Always use filters to avoid creating backups unnecessarily.
- Limit the number of stored snapshots to control costs.

---

## Folder Structure

```
my-python-project/
├── volumebackups.py
├── cleanup-snapshots.py
├── restore-volume.py
└── README.md
```

---

## Author

Created as part of the **TechWorld with Nana** DevOps Bootcamp by [shlaskin101](https://github.com/shlaskin101).

---

## License

This project is licensed under the MIT License.
