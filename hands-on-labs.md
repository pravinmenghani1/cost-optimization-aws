# AWS Cost Optimization - Hands-on Labs

## 🧪 Lab Setup Requirements

### Prerequisites:
- AWS CLI configured with appropriate permissions
- Python 3.8+ with boto3 installed
- Access to AWS Cost Explorer API
- Basic familiarity with AWS services

### Required IAM Permissions:
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ce:*",
                "ec2:Describe*",
                "cloudwatch:GetMetricStatistics",
                "s3:ListBucket",
                "s3:GetBucketLocation",
                "rds:Describe*",
                "autoscaling:Describe*"
            ],
            "Resource": "*"
        }
    ]
}
```

## 🔬 Lab 1: AWS Cost Analysis with CLI

### Objective:
Learn to analyze AWS costs using CLI commands and identify optimization opportunities.

### Step 1: Basic Cost Analysis
```bash
# Get overall cost for last month
aws ce get-cost-and-usage \
    --time-period Start=2025-08-01,End=2025-08-31 \
    --granularity MONTHLY \
    --metrics BlendedCost \
    --output table

# Get costs by service
aws ce get-cost-and-usage \
    --time-period Start=2025-08-01,End=2025-08-31 \
    --granularity MONTHLY \
    --metrics BlendedCost \
    --group-by Type=DIMENSION,Key=SERVICE \
    --output table

# Get daily costs for trend analysis
aws ce get-cost-and-usage \
    --time-period Start=2024-01-01,End=2024-01-31 \
    --granularity DAILY \
    --metrics BlendedCost \
    --output json > daily_costs.json
```

### Step 2: Advanced Cost Queries
```bash
# Costs by linked account
aws ce get-cost-and-usage \
    --time-period Start=2024-01-01,End=2024-01-31 \
    --granularity MONTHLY \
    --metrics BlendedCost \
    --group-by Type=DIMENSION,Key=LINKED_ACCOUNT \
    --output table

# Costs by region
aws ce get-cost-and-usage \
    --time-period Start=2024-01-01,End=2024-01-31 \
    --granularity MONTHLY \
    --metrics BlendedCost \
    --group-by Type=DIMENSION,Key=REGION \
    --output table

# EC2 instance type costs
aws ce get-cost-and-usage \
    --time-period Start=2024-01-01,End=2024-01-31 \
    --granularity MONTHLY \
    --metrics BlendedCost \
    --group-by Type=DIMENSION,Key=INSTANCE_TYPE \
    --filter file://ec2-filter.json \
    --output table
```

### Step 3: Create Cost Filter Files
```bash
# Create EC2 filter
cat > ec2-filter.json << EOF
{
    "Dimensions": {
        "Key": "SERVICE",
        "Values": ["Amazon Elastic Compute Cloud - Compute"]
    }
}
EOF

# Create S3 filter
cat > s3-filter.json << EOF
{
    "Dimensions": {
        "Key": "SERVICE",
        "Values": ["Amazon Simple Storage Service"]
    }
}
EOF
```

## 🔬 Lab 2: EC2 Right-sizing Analysis

### Objective:
Identify oversized EC2 instances and calculate potential savings.

### Step 1: Get EC2 Instance Information
```bash
# List all running instances with details
aws ec2 describe-instances \
    --filters "Name=instance-state-name,Values=running" \
    --query 'Reservations[].Instances[].[InstanceId,InstanceType,LaunchTime,Tags[?Key==`Name`].Value|[0]]' \
    --output table

# Get instance utilization data
aws cloudwatch get-metric-statistics \
    --namespace AWS/EC2 \
    --metric-name CPUUtilization \
    --dimensions Name=InstanceId,Value=i-1234567890abcdef0 \
    --start-time 2024-01-01T00:00:00Z \
    --end-time 2024-01-31T23:59:59Z \
    --period 3600 \
    --statistics Average,Maximum \
    --output json
```

### Step 2: Python Script for Right-sizing Analysis
```python
#!/usr/bin/env python3
import boto3
import json
from datetime import datetime, timedelta

def analyze_ec2_rightsizing():
    ec2 = boto3.client('ec2')
    cloudwatch = boto3.client('cloudwatch')
    
    # Get all running instances
    instances = ec2.describe_instances(
        Filters=[{'Name': 'instance-state-name', 'Values': ['running']}]
    )
    
    recommendations = []
    
    for reservation in instances['Reservations']:
        for instance in reservation['Instances']:
            instance_id = instance['InstanceId']
            instance_type = instance['InstanceType']
            
            # Get CPU utilization for last 30 days
            end_time = datetime.utcnow()
            start_time = end_time - timedelta(days=30)
            
            cpu_metrics = cloudwatch.get_metric_statistics(
                Namespace='AWS/EC2',
                MetricName='CPUUtilization',
                Dimensions=[{'Name': 'InstanceId', 'Value': instance_id}],
                StartTime=start_time,
                EndTime=end_time,
                Period=3600,
                Statistics=['Average', 'Maximum']
            )
            
            if cpu_metrics['Datapoints']:
                avg_cpu = sum(dp['Average'] for dp in cpu_metrics['Datapoints']) / len(cpu_metrics['Datapoints'])
                max_cpu = max(dp['Maximum'] for dp in cpu_metrics['Datapoints'])
                
                # Right-sizing logic
                if avg_cpu < 10 and max_cpu < 30:
                    recommendation = "Consider downsizing or stopping"
                elif avg_cpu < 25 and max_cpu < 50:
                    recommendation = "Consider smaller instance type"
                else:
                    recommendation = "Appropriately sized"
                
                recommendations.append({
                    'InstanceId': instance_id,
                    'InstanceType': instance_type,
                    'AvgCPU': round(avg_cpu, 2),
                    'MaxCPU': round(max_cpu, 2),
                    'Recommendation': recommendation
                })
    
    return recommendations

if __name__ == "__main__":
    results = analyze_ec2_rightsizing()
    print(json.dumps(results, indent=2))
```

## 🔬 Lab 3: S3 Storage Optimization

### Objective:
Analyze S3 storage usage and implement cost-effective storage classes.

### Step 1: S3 Storage Analysis
```bash
# List all buckets with creation date
aws s3api list-buckets --query 'Buckets[].[Name,CreationDate]' --output table

# Get bucket sizes (requires CloudWatch metrics enabled)
aws cloudwatch get-metric-statistics \
    --namespace AWS/S3 \
    --metric-name BucketSizeBytes \
    --dimensions Name=BucketName,Value=my-bucket Name=StorageType,Value=StandardStorage \
    --start-time 2024-01-01T00:00:00Z \
    --end-time 2024-01-31T23:59:59Z \
    --period 86400 \
    --statistics Average \
    --output table

# Analyze object access patterns
aws s3api list-objects-v2 \
    --bucket my-bucket \
    --query 'Contents[].[Key,LastModified,Size,StorageClass]' \
    --output table
```

### Step 2: Storage Class Transition Script
```python
#!/usr/bin/env python3
import boto3
from datetime import datetime, timedelta

def analyze_s3_optimization():
    s3 = boto3.client('s3')
    
    # List all buckets
    buckets = s3.list_buckets()['Buckets']
    
    recommendations = []
    
    for bucket in buckets:
        bucket_name = bucket['Name']
        
        try:
            # Get bucket lifecycle configuration
            try:
                lifecycle = s3.get_bucket_lifecycle_configuration(Bucket=bucket_name)
                has_lifecycle = True
            except:
                has_lifecycle = False
            
            # Analyze objects
            objects = s3.list_objects_v2(Bucket=bucket_name)
            
            if 'Contents' in objects:
                total_size = sum(obj['Size'] for obj in objects['Contents'])
                old_objects = 0
                very_old_objects = 0
                
                cutoff_30_days = datetime.now() - timedelta(days=30)
                cutoff_90_days = datetime.now() - timedelta(days=90)
                
                for obj in objects['Contents']:
                    if obj['LastModified'].replace(tzinfo=None) < cutoff_30_days:
                        old_objects += 1
                    if obj['LastModified'].replace(tzinfo=None) < cutoff_90_days:
                        very_old_objects += 1
                
                # Generate recommendations
                recommendation = {
                    'BucketName': bucket_name,
                    'TotalObjects': len(objects['Contents']),
                    'TotalSizeGB': round(total_size / (1024**3), 2),
                    'ObjectsOlderThan30Days': old_objects,
                    'ObjectsOlderThan90Days': very_old_objects,
                    'HasLifecyclePolicy': has_lifecycle,
                    'Recommendations': []
                }
                
                if not has_lifecycle and old_objects > 0:
                    recommendation['Recommendations'].append("Implement lifecycle policy")
                
                if old_objects > len(objects['Contents']) * 0.5:
                    recommendation['Recommendations'].append("Consider IA storage class")
                
                if very_old_objects > 0:
                    recommendation['Recommendations'].append("Consider Glacier for archival")
                
                recommendations.append(recommendation)
        
        except Exception as e:
            print(f"Error analyzing bucket {bucket_name}: {e}")
    
    return recommendations

if __name__ == "__main__":
    import json
    results = analyze_s3_optimization()
    print(json.dumps(results, indent=2, default=str))
```

## 🔬 Lab 4: Auto-scaling Configuration

### Objective:
Implement intelligent auto-scaling policies for cost optimization.

### Step 1: Create Auto Scaling Group
```bash
# Create launch template
aws ec2 create-launch-template \
    --launch-template-name cost-optimized-template \
    --launch-template-data '{
        "ImageId": "ami-0abcdef1234567890",
        "InstanceType": "t3.micro",
        "SecurityGroupIds": ["sg-12345678"],
        "IamInstanceProfile": {"Name": "EC2-Role"},
        "UserData": "IyEvYmluL2Jhc2gKZWNobyAiSGVsbG8gV29ybGQi"
    }'

# Create Auto Scaling Group
aws autoscaling create-auto-scaling-group \
    --auto-scaling-group-name cost-optimized-asg \
    --launch-template LaunchTemplateName=cost-optimized-template,Version=1 \
    --min-size 1 \
    --max-size 10 \
    --desired-capacity 2 \
    --vpc-zone-identifier "subnet-12345678,subnet-87654321" \
    --health-check-type ELB \
    --health-check-grace-period 300
```

### Step 2: Configure Scaling Policies
```bash
# Scale-out policy
aws autoscaling put-scaling-policy \
    --auto-scaling-group-name cost-optimized-asg \
    --policy-name scale-out-policy \
    --policy-type TargetTrackingScaling \
    --target-tracking-configuration '{
        "TargetValue": 70.0,
        "PredefinedMetricSpecification": {
            "PredefinedMetricType": "ASGAverageCPUUtilization"
        },
        "ScaleOutCooldown": 300,
        "ScaleInCooldown": 300
    }'

# Predictive scaling policy
aws autoscaling put-scaling-policy \
    --auto-scaling-group-name cost-optimized-asg \
    --policy-name predictive-scaling-policy \
    --policy-type PredictiveScaling \
    --predictive-scaling-configuration '{
        "MetricSpecifications": [{
            "TargetValue": 70.0,
            "PredefinedMetricSpecification": {
                "PredefinedMetricType": "ASGAverageCPUUtilization"
            }
        }],
        "Mode": "ForecastAndScale",
        "SchedulingBufferTime": 300
    }'
```

## 🔬 Lab 5: ML Cost Tracking Implementation

### Objective:
Implement comprehensive cost tracking for ML workloads.

### Step 1: SageMaker Cost Analysis
```python
#!/usr/bin/env python3
import boto3
import json
from datetime import datetime, timedelta

def analyze_sagemaker_costs():
    sagemaker = boto3.client('sagemaker')
    ce = boto3.client('ce')
    
    # Get SageMaker training jobs
    training_jobs = sagemaker.list_training_jobs(
        SortBy='CreationTime',
        SortOrder='Descending',
        MaxResults=50
    )
    
    # Get SageMaker endpoints
    endpoints = sagemaker.list_endpoints()
    
    # Get cost data for SageMaker
    end_time = datetime.utcnow()
    start_time = end_time - timedelta(days=30)
    
    sagemaker_costs = ce.get_cost_and_usage(
        TimePeriod={
            'Start': start_time.strftime('%Y-%m-%d'),
            'End': end_time.strftime('%Y-%m-%d')
        },
        Granularity='DAILY',
        Metrics=['BlendedCost'],
        Filter={
            'Dimensions': {
                'Key': 'SERVICE',
                'Values': ['Amazon SageMaker']
            }
        }
    )
    
    analysis = {
        'TrainingJobs': len(training_jobs['TrainingJobSummaries']),
        'ActiveEndpoints': len(endpoints['Endpoints']),
        'TotalCostLast30Days': sum(
            float(result['Total']['BlendedCost']['Amount'])
            for result in sagemaker_costs['ResultsByTime']
        ),
        'RecentTrainingJobs': []
    }
    
    # Analyze recent training jobs
    for job in training_jobs['TrainingJobSummaries'][:10]:
        job_details = sagemaker.describe_training_job(
            TrainingJobName=job['TrainingJobName']
        )
        
        # Calculate training duration
        start = job_details['TrainingStartTime']
        end = job_details.get('TrainingEndTime', datetime.utcnow())
        duration_hours = (end - start).total_seconds() / 3600
        
        # Estimate cost based on instance type and duration
        instance_type = job_details['ResourceConfig']['InstanceType']
        instance_count = job_details['ResourceConfig']['InstanceCount']
        
        # Simplified cost calculation (you'd use actual pricing)
        estimated_cost = duration_hours * instance_count * get_instance_cost(instance_type)
        
        analysis['RecentTrainingJobs'].append({
            'JobName': job['TrainingJobName'],
            'Status': job['TrainingJobStatus'],
            'InstanceType': instance_type,
            'InstanceCount': instance_count,
            'DurationHours': round(duration_hours, 2),
            'EstimatedCost': round(estimated_cost, 2)
        })
    
    return analysis

def get_instance_cost(instance_type):
    # Simplified pricing - use AWS Pricing API for accurate costs
    pricing = {
        'ml.m5.large': 0.115,
        'ml.m5.xlarge': 0.230,
        'ml.p3.2xlarge': 3.825,
        'ml.p3.8xlarge': 15.300
    }
    return pricing.get(instance_type, 0.115)

if __name__ == "__main__":
    results = analyze_sagemaker_costs()
    print(json.dumps(results, indent=2, default=str))
```

### Step 2: Cost Tagging Strategy for ML
```python
#!/usr/bin/env python3
import boto3

def implement_ml_cost_tagging():
    sagemaker = boto3.client('sagemaker')
    
    # Standard ML cost tags
    ml_tags = [
        {'Key': 'Project', 'Value': 'recommendation-engine'},
        {'Key': 'Environment', 'Value': 'development'},
        {'Key': 'Team', 'Value': 'ml-team'},
        {'Key': 'CostCenter', 'Value': 'engineering'},
        {'Key': 'ExperimentId', 'Value': 'exp-001'},
        {'Key': 'ModelVersion', 'Value': 'v1.2.3'}
    ]
    
    # Tag training jobs
    training_jobs = sagemaker.list_training_jobs(MaxResults=50)
    
    for job in training_jobs['TrainingJobSummaries']:
        try:
            sagemaker.add_tags(
                ResourceArn=job['TrainingJobArn'],
                Tags=ml_tags
            )
            print(f"Tagged training job: {job['TrainingJobName']}")
        except Exception as e:
            print(f"Error tagging {job['TrainingJobName']}: {e}")
    
    # Tag endpoints
    endpoints = sagemaker.list_endpoints()
    
    for endpoint in endpoints['Endpoints']:
        try:
            sagemaker.add_tags(
                ResourceArn=endpoint['EndpointArn'],
                Tags=ml_tags
            )
            print(f"Tagged endpoint: {endpoint['EndpointName']}")
        except Exception as e:
            print(f"Error tagging {endpoint['EndpointName']}: {e}")

if __name__ == "__main__":
    implement_ml_cost_tagging()
```

## 🔬 Lab 6: Automated Cost Monitoring

### Objective:
Set up automated cost monitoring and alerting system.

### Step 1: CloudWatch Cost Alerts
```bash
# Create SNS topic for cost alerts
aws sns create-topic --name cost-alerts

# Subscribe email to topic
aws sns subscribe \
    --topic-arn arn:aws:sns:us-east-1:123456789012:cost-alerts \
    --protocol email \
    --notification-endpoint your-email@example.com

# Create budget with alert
aws budgets create-budget \
    --account-id 123456789012 \
    --budget '{
        "BudgetName": "Monthly-Cost-Budget",
        "BudgetLimit": {
            "Amount": "1000",
            "Unit": "USD"
        },
        "TimeUnit": "MONTHLY",
        "BudgetType": "COST"
    }' \
    --notifications-with-subscribers '[{
        "Notification": {
            "NotificationType": "ACTUAL",
            "ComparisonOperator": "GREATER_THAN",
            "Threshold": 80
        },
        "Subscribers": [{
            "SubscriptionType": "EMAIL",
            "Address": "your-email@example.com"
        }]
    }]'
```

### Step 2: Lambda Cost Monitor Function
```python
#!/usr/bin/env python3
import boto3
import json
from datetime import datetime, timedelta

def lambda_handler(event, context):
    ce = boto3.client('ce')
    sns = boto3.client('sns')
    
    # Get yesterday's costs
    yesterday = datetime.utcnow() - timedelta(days=1)
    day_before = yesterday - timedelta(days=1)
    
    costs = ce.get_cost_and_usage(
        TimePeriod={
            'Start': day_before.strftime('%Y-%m-%d'),
            'End': yesterday.strftime('%Y-%m-%d')
        },
        Granularity='DAILY',
        Metrics=['BlendedCost'],
        GroupBy=[
            {'Type': 'DIMENSION', 'Key': 'SERVICE'}
        ]
    )
    
    # Analyze costs
    total_cost = 0
    service_costs = []
    
    for result in costs['ResultsByTime']:
        for group in result['Groups']:
            service = group['Keys'][0]
            cost = float(group['Metrics']['BlendedCost']['Amount'])
            total_cost += cost
            
            if cost > 0:
                service_costs.append({
                    'service': service,
                    'cost': cost
                })
    
    # Sort by cost
    service_costs.sort(key=lambda x: x['cost'], reverse=True)
    
    # Check for anomalies (simplified)
    if total_cost > 100:  # Threshold
        message = f"High daily cost detected: ${total_cost:.2f}\n\n"
        message += "Top services:\n"
        
        for service in service_costs[:5]:
            message += f"- {service['service']}: ${service['cost']:.2f}\n"
        
        # Send alert
        sns.publish(
            TopicArn='arn:aws:sns:us-east-1:123456789012:cost-alerts',
            Subject='AWS Cost Alert',
            Message=message
        )
    
    return {
        'statusCode': 200,
        'body': json.dumps({
            'total_cost': total_cost,
            'top_services': service_costs[:5]
        })
    }
```

## 📊 Lab Results Analysis

### Expected Outcomes:
1. **Cost Visibility:** 90% improvement in cost attribution accuracy
2. **Right-sizing:** 20-40% reduction in compute costs
3. **Storage Optimization:** 15-30% reduction in storage costs
4. **Auto-scaling:** 25-50% reduction in over-provisioning
5. **ML Optimization:** 30-60% reduction in training costs

### Success Metrics:
- Cost per transaction reduction
- Resource utilization improvement
- Faster identification of cost anomalies
- Improved budget accuracy
- Enhanced cost governance

This hands-on lab guide provides practical, executable examples that participants can use to implement real cost optimizations in their AWS environments.
