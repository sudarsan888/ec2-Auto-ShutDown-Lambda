## EC2 Auto Shutdown using AWS Lambda + EventBridge

## 📌 Overview
This project automatically stops EC2 instances on a schedule using AWS Lambda (Python boto3) and EventBridge.  
It helps reduce costs by shutting down unused instances at specific times.

---

## 🛠 Steps
1. Create an *IAM Role* with ec2:StopInstances and CloudWatch Logs permissions.
2. Create a *Lambda Function* and add the Python code.
3. Increase *Lambda Timeout* (default 3s → 30s).
4. Create an *EventBridge Rule* (cron) to trigger Lambda daily at 7:30 PM IST.
5. Lambda executes → EC2 instance automatically stops.

---

## 💻 Code (lambda_function.py)
```python
import boto3

def lambda_handler(event, context):
    ec2 = boto3.client("ec2", region_name="us-east-1")
    ec2.stop_instances(InstanceIds=["i-0xxxxxxxxxxxxxxx"])
    return "EC2 Stop Triggered Successfully"