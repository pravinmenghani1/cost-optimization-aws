# AWS Cost Optimization Toolkit & Resources

## 🧰 Essential Tools & Scripts

### 1. Cost Analysis Dashboard (Python)
```python
#!/usr/bin/env python3
"""
AWS Cost Optimization Dashboard
Generates comprehensive cost analysis reports
"""

import boto3
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from datetime import datetime, timedelta
import json

class CostOptimizationDashboard:
    def __init__(self, profile_name=None):
        self.session = boto3.Session(profile_name=profile_name)
        self.ce = self.session.client('ce')
        self.ec2 = self.session.client('ec2')
        self.cloudwatch = self.session.client('cloudwatch')
        
    def get_cost_trends(self, days=30):
        """Get daily cost trends for the specified period"""
        end_date = datetime.utcnow()
        start_date = end_date - timedelta(days=days)
        
        response = self.ce.get_cost_and_usage(
            TimePeriod={
                'Start': start_date.strftime('%Y-%m-%d'),
                'End': end_date.strftime('%Y-%m-%d')
            },
            Granularity='DAILY',
            Metrics=['BlendedCost']
        )
        
        costs = []
        for result in response['ResultsByTime']:
            costs.append({
                'date': result['TimePeriod']['Start'],
                'cost': float(result['Total']['BlendedCost']['Amount'])
            })
        
        return pd.DataFrame(costs)
    
    def get_service_costs(self, days=30):
        """Get costs broken down by AWS service"""
        end_date = datetime.utcnow()
        start_date = end_date - timedelta(days=days)
        
        response = self.ce.get_cost_and_usage(
            TimePeriod={
                'Start': start_date.strftime('%Y-%m-%d'),
                'End': end_date.strftime('%Y-%m-%d')
            },
            Granularity='MONTHLY',
            Metrics=['BlendedCost'],
            GroupBy=[{'Type': 'DIMENSION', 'Key': 'SERVICE'}]
        )
        
        services = []
        for result in response['ResultsByTime']:
            for group in result['Groups']:
                services.append({
                    'service': group['Keys'][0],
                    'cost': float(group['Metrics']['BlendedCost']['Amount'])
                })
        
        return pd.DataFrame(services).sort_values('cost', ascending=False)
    
    def analyze_ec2_utilization(self):
        """Analyze EC2 instance utilization"""
        instances = self.ec2.describe_instances(
            Filters=[{'Name': 'instance-state-name', 'Values': ['running']}]
        )
        
        utilization_data = []
        
        for reservation in instances['Reservations']:
            for instance in reservation['Instances']:
                instance_id = instance['InstanceId']
                instance_type = instance['InstanceType']
                
                # Get CPU utilization
                end_time = datetime.utcnow()
                start_time = end_time - timedelta(days=7)
                
                try:
                    cpu_metrics = self.cloudwatch.get_metric_statistics(
                        Namespace='AWS/EC2',
                        MetricName='CPUUtilization',
                        Dimensions=[{'Name': 'InstanceId', 'Value': instance_id}],
                        StartTime=start_time,
                        EndTime=end_time,
                        Period=3600,
                        Statistics=['Average']
                    )
                    
                    if cpu_metrics['Datapoints']:
                        avg_cpu = sum(dp['Average'] for dp in cpu_metrics['Datapoints']) / len(cpu_metrics['Datapoints'])
                    else:
                        avg_cpu = 0
                    
                    utilization_data.append({
                        'instance_id': instance_id,
                        'instance_type': instance_type,
                        'avg_cpu': avg_cpu,
                        'recommendation': self._get_rightsizing_recommendation(avg_cpu, instance_type)
                    })
                    
                except Exception as e:
                    print(f"Error getting metrics for {instance_id}: {e}")
        
        return pd.DataFrame(utilization_data)
    
    def _get_rightsizing_recommendation(self, avg_cpu, instance_type):
        """Generate right-sizing recommendations"""
        if avg_cpu < 5:
            return "Consider stopping or downsizing significantly"
        elif avg_cpu < 15:
            return "Consider downsizing"
        elif avg_cpu < 30:
            return "Monitor closely, potential for optimization"
        elif avg_cpu > 80:
            return "Consider upsizing"
        else:
            return "Appropriately sized"
    
    def generate_report(self):
        """Generate comprehensive cost optimization report"""
        print("🔍 Generating AWS Cost Optimization Report...")
        
        # Cost trends
        cost_trends = self.get_cost_trends()
        total_cost = cost_trends['cost'].sum()
        avg_daily_cost = cost_trends['cost'].mean()
        
        print(f"\n💰 Cost Summary (Last 30 days):")
        print(f"Total Cost: ${total_cost:.2f}")
        print(f"Average Daily Cost: ${avg_daily_cost:.2f}")
        
        # Service breakdown
        service_costs = self.get_service_costs()
        print(f"\n🏢 Top 10 Services by Cost:")
        for _, row in service_costs.head(10).iterrows():
            print(f"  {row['service']}: ${row['cost']:.2f}")
        
        # EC2 utilization
        ec2_data = self.analyze_ec2_utilization()
        if not ec2_data.empty:
            print(f"\n🖥️  EC2 Optimization Opportunities:")
            underutilized = ec2_data[ec2_data['avg_cpu'] < 15]
            print(f"  Underutilized instances: {len(underutilized)}")
            
            for _, row in underutilized.iterrows():
                print(f"    {row['instance_id']} ({row['instance_type']}): {row['avg_cpu']:.1f}% CPU - {row['recommendation']}")
        
        return {
            'cost_trends': cost_trends,
            'service_costs': service_costs,
            'ec2_utilization': ec2_data
        }

if __name__ == "__main__":
    dashboard = CostOptimizationDashboard()
    report = dashboard.generate_report()
```

### 2. Automated Resource Cleanup Script
```bash
#!/bin/bash
# AWS Resource Cleanup Script
# Identifies and optionally removes unused resources

set -e

echo "🧹 AWS Resource Cleanup Analysis"
echo "================================"

# Check for unused EBS volumes
echo "📀 Checking for unused EBS volumes..."
aws ec2 describe-volumes \
    --filters Name=status,Values=available \
    --query 'Volumes[*].[VolumeId,Size,CreateTime,VolumeType]' \
    --output table

# Check for unused Elastic IPs
echo "🌐 Checking for unused Elastic IPs..."
aws ec2 describe-addresses \
    --query 'Addresses[?!InstanceId].[PublicIp,AllocationId]' \
    --output table

# Check for old snapshots (older than 30 days)
echo "📸 Checking for old snapshots..."
CUTOFF_DATE=$(date -d '30 days ago' '+%Y-%m-%d')
aws ec2 describe-snapshots \
    --owner-ids self \
    --query "Snapshots[?StartTime<='$CUTOFF_DATE'].[SnapshotId,StartTime,VolumeSize,Description]" \
    --output table

# Check for unused security groups
echo "🔒 Checking for unused security groups..."
aws ec2 describe-security-groups \
    --query 'SecurityGroups[?GroupName!=`default`].[GroupId,GroupName]' \
    --output json | jq -r '.[] | @tsv' | while read -r group_id group_name; do
    
    # Check if security group is attached to any instances
    instances=$(aws ec2 describe-instances \
        --filters "Name=instance.group-id,Values=$group_id" \
        --query 'Reservations[].Instances[].InstanceId' \
        --output text)
    
    if [ -z "$instances" ]; then
        echo "Unused security group: $group_id ($group_name)"
    fi
done

# Check for unused load balancers
echo "⚖️ Checking for load balancers with no targets..."
aws elbv2 describe-load-balancers \
    --query 'LoadBalancers[].[LoadBalancerName,LoadBalancerArn]' \
    --output json | jq -r '.[] | @tsv' | while read -r lb_name lb_arn; do
    
    target_groups=$(aws elbv2 describe-target-groups \
        --load-balancer-arn "$lb_arn" \
        --query 'TargetGroups[].TargetGroupArn' \
        --output text)
    
    if [ -n "$target_groups" ]; then
        for tg_arn in $target_groups; do
            healthy_targets=$(aws elbv2 describe-target-health \
                --target-group-arn "$tg_arn" \
                --query 'TargetHealthDescriptions[?TargetHealth.State==`healthy`]' \
                --output text)
            
            if [ -z "$healthy_targets" ]; then
                echo "Load balancer with no healthy targets: $lb_name"
            fi
        done
    else
        echo "Load balancer with no target groups: $lb_name"
    fi
done

echo "✅ Resource cleanup analysis complete!"
```

### 3. Cost Anomaly Detection
```python
#!/usr/bin/env python3
"""
AWS Cost Anomaly Detection
Uses statistical methods to identify unusual spending patterns
"""

import boto3
import numpy as np
import pandas as pd
from datetime import datetime, timedelta
from scipy import stats
import json

class CostAnomalyDetector:
    def __init__(self, profile_name=None):
        self.session = boto3.Session(profile_name=profile_name)
        self.ce = self.session.client('ce')
        
    def get_historical_costs(self, days=90):
        """Get historical daily costs"""
        end_date = datetime.utcnow()
        start_date = end_date - timedelta(days=days)
        
        response = self.ce.get_cost_and_usage(
            TimePeriod={
                'Start': start_date.strftime('%Y-%m-%d'),
                'End': end_date.strftime('%Y-%m-%d')
            },
            Granularity='DAILY',
            Metrics=['BlendedCost']
        )
        
        costs = []
        for result in response['ResultsByTime']:
            costs.append({
                'date': datetime.strptime(result['TimePeriod']['Start'], '%Y-%m-%d'),
                'cost': float(result['Total']['BlendedCost']['Amount'])
            })
        
        return pd.DataFrame(costs)
    
    def detect_anomalies(self, threshold=2.5):
        """Detect cost anomalies using statistical methods"""
        df = self.get_historical_costs()
        
        # Calculate rolling statistics
        df['rolling_mean'] = df['cost'].rolling(window=7).mean()
        df['rolling_std'] = df['cost'].rolling(window=7).std()
        
        # Calculate z-scores
        df['z_score'] = np.abs((df['cost'] - df['rolling_mean']) / df['rolling_std'])
        
        # Identify anomalies
        df['is_anomaly'] = df['z_score'] > threshold
        
        # Get recent anomalies (last 7 days)
        recent_date = datetime.utcnow() - timedelta(days=7)
        recent_anomalies = df[
            (df['date'] >= recent_date) & 
            (df['is_anomaly'] == True)
        ]
        
        return df, recent_anomalies
    
    def analyze_service_anomalies(self, days=30):
        """Detect anomalies at service level"""
        end_date = datetime.utcnow()
        start_date = end_date - timedelta(days=days)
        
        # Get current period costs by service
        current_response = self.ce.get_cost_and_usage(
            TimePeriod={
                'Start': (end_date - timedelta(days=7)).strftime('%Y-%m-%d'),
                'End': end_date.strftime('%Y-%m-%d')
            },
            Granularity='MONTHLY',
            Metrics=['BlendedCost'],
            GroupBy=[{'Type': 'DIMENSION', 'Key': 'SERVICE'}]
        )
        
        # Get previous period costs by service
        previous_response = self.ce.get_cost_and_usage(
            TimePeriod={
                'Start': (end_date - timedelta(days=14)).strftime('%Y-%m-%d'),
                'End': (end_date - timedelta(days=7)).strftime('%Y-%m-%d')
            },
            Granularity='MONTHLY',
            Metrics=['BlendedCost'],
            GroupBy=[{'Type': 'DIMENSION', 'Key': 'SERVICE'}]
        )
        
        # Compare costs
        current_costs = {}
        previous_costs = {}
        
        for result in current_response['ResultsByTime']:
            for group in result['Groups']:
                service = group['Keys'][0]
                cost = float(group['Metrics']['BlendedCost']['Amount'])
                current_costs[service] = cost
        
        for result in previous_response['ResultsByTime']:
            for group in result['Groups']:
                service = group['Keys'][0]
                cost = float(group['Metrics']['BlendedCost']['Amount'])
                previous_costs[service] = cost
        
        # Find significant changes
        anomalies = []
        for service in current_costs:
            current = current_costs[service]
            previous = previous_costs.get(service, 0)
            
            if previous > 0:
                change_percent = ((current - previous) / previous) * 100
                if abs(change_percent) > 50 and abs(current - previous) > 10:
                    anomalies.append({
                        'service': service,
                        'current_cost': current,
                        'previous_cost': previous,
                        'change_percent': change_percent,
                        'change_amount': current - previous
                    })
        
        return sorted(anomalies, key=lambda x: abs(x['change_percent']), reverse=True)
    
    def generate_anomaly_report(self):
        """Generate comprehensive anomaly report"""
        print("🚨 AWS Cost Anomaly Detection Report")
        print("====================================")
        
        # Daily anomalies
        df, recent_anomalies = self.detect_anomalies()
        
        if not recent_anomalies.empty:
            print(f"\n📊 Daily Cost Anomalies (Last 7 days):")
            for _, row in recent_anomalies.iterrows():
                print(f"  {row['date'].strftime('%Y-%m-%d')}: ${row['cost']:.2f} (Z-score: {row['z_score']:.2f})")
        else:
            print("\n✅ No daily cost anomalies detected in the last 7 days")
        
        # Service-level anomalies
        service_anomalies = self.analyze_service_anomalies()
        
        if service_anomalies:
            print(f"\n🏢 Service-Level Cost Changes:")
            for anomaly in service_anomalies[:10]:
                direction = "↗️" if anomaly['change_percent'] > 0 else "↘️"
                print(f"  {direction} {anomaly['service']}: {anomaly['change_percent']:+.1f}% (${anomaly['change_amount']:+.2f})")
        else:
            print("\n✅ No significant service-level cost changes detected")
        
        return {
            'daily_anomalies': recent_anomalies,
            'service_anomalies': service_anomalies
        }

if __name__ == "__main__":
    detector = CostAnomalyDetector()
    report = detector.generate_anomaly_report()
```

## 📚 Additional Resources & References

### AWS Cost Optimization Tools:
1. **AWS Cost Explorer** - Native cost analysis and visualization
2. **AWS Budgets** - Cost and usage budgets with alerts
3. **AWS Cost Anomaly Detection** - ML-powered anomaly detection
4. **AWS Compute Optimizer** - Right-sizing recommendations
5. **AWS Trusted Advisor** - Cost optimization recommendations
6. **AWS Well-Architected Tool** - Cost optimization pillar assessment

### Third-Party Tools:
1. **CloudHealth by VMware** - Multi-cloud cost management
2. **Cloudability by Apptio** - FinOps platform
3. **ParkMyCloud** - Automated resource scheduling
4. **Spot.io** - Spot instance management
5. **Densify** - Resource optimization platform

### Useful AWS CLI Commands:
```bash
# Cost and billing commands
aws ce get-cost-and-usage --help
aws budgets describe-budgets --help
aws ce get-rightsizing-recommendation --help
aws ce get-savings-utilization --help

# Resource optimization commands
aws ec2 describe-instances --help
aws autoscaling describe-auto-scaling-groups --help
aws s3api get-bucket-lifecycle-configuration --help
aws rds describe-db-instances --help
```

### Cost Optimization Checklists:

#### Monthly Review Checklist:
- [ ] Review cost trends and anomalies
- [ ] Analyze top spending services
- [ ] Check Reserved Instance utilization
- [ ] Review Savings Plans coverage
- [ ] Identify unused resources
- [ ] Validate tagging compliance
- [ ] Update budgets and forecasts

#### Quarterly Optimization Sprint:
- [ ] Comprehensive right-sizing analysis
- [ ] Storage lifecycle optimization
- [ ] Auto-scaling policy tuning
- [ ] ML workload optimization
- [ ] Network and data transfer analysis
- [ ] Database performance vs cost review
- [ ] Serverless optimization assessment

### Key Performance Indicators (KPIs):
1. **Cost Efficiency Metrics:**
   - Cost per transaction
   - Cost per user
   - Cost per GB processed
   - Revenue per dollar spent

2. **Resource Utilization:**
   - Average CPU utilization
   - Memory utilization
   - Storage utilization
   - Network utilization

3. **Optimization Success:**
   - Monthly cost reduction %
   - Savings from right-sizing
   - Reserved Instance coverage
   - Spot instance adoption rate

This comprehensive toolkit provides everything needed to implement and maintain effective AWS cost optimization practices.
