# KafkaConnect [json]

## Prerequisites

Before proceeding, ensure you have the following tools installed:

- Rancher Desktop – Required for running Kubernetes locally (alternative to Docker Desktop). Please keep it running.
- Java – Needed for running Java applications and scripts. Recommended Java version - openjdk 11.
- Python 3 – Needed for running Python-based applications and scripts. Recommended Python version - 3.13.(latest version).
- AWS CLI – Used to interact with AWS services and manage resources.
- Terraform – Infrastructure as Code (IaC) tool for provisioning AWS resources.
- Spark – Unified analytics engine for large-scale data processing; required to run Spark jobs using spark-submit.
- dos2unix - command-line tool that converts Windows-style endings (CRLF) to Unix (LF).
- eksctl – Command-line tool for creating and managing Kubernetes clusters on AWS EKS.

📘 Follow the full setup instructions for [Windows environment setup](./setup-windows.md)<br>
🍎 Follow the full setup instructions for [MacOS environment setup](./setup-macos.md)<br>
🐧 Follow the full setup instructions for [Ubuntu 24.10 environment setup](./setup-ubuntu.md)

📌 **Important Guidelines**
Please read the instructions carefully before proceeding. Follow these guidelines to avoid mistakes:

- If you see `<SOME_TEXT_HERE>`, you need to **replace this text and the brackets** with the appropriate value as described in the instructions.
- Follow the steps in order to ensure proper setup.
- Pay attention to **bolded notes**, warnings, or important highlights throughout the document.
- Clean Up AWS Resources Before Proceeding. Since you are using a **free-tier** AWS account, it’s crucial to clean up any leftover resources from previous lessons or deployments before proceeding. Free-tier accounts have strict resource quotas, and exceeding these limits may cause deployment failures.

## Prerequisites
- An active AWS account.
- Appropriate IAM permissions to create users and generate access keys (administrator access is recommended for initial setup).

## 1. AWS CLI Setup

### Log in to AWS Management Console
- Open your web browser and navigate to the [AWS Management Console](https://aws.amazon.com/console/).
- Log in using your AWS account credentials.

###  Create a New IAM User
- In the AWS Console, locate the search bar and type **IAM**, then select **IAM** from the list.
- In the left-hand navigation pane, click **Users**.

#### Create a User and Add to a Group
1. Click **Add user**.
2. Enter a  **User name**.
3. Under **Select AWS access type**, check **Programmatic access**.
4. Click **Next: Permissions**.
5. Choose **Add user to group**.
   - If a suitable group exists, select it.
   - Otherwise, create a new group by clicking **Create group**, enter a  **User group name** then assign the **AdministratorAccess** policy to the group.
6. Click **Next**.
7. Click **Create user**.

###  Retrieve Your Access Keys

- **Important:** Copy and store the **SecretAccessKey** and **AccessKeyId** immediately.
The next time you will run the command the new access key will be generated, and the old one will be deleted.

    ```bash
    aws iam create-access-key --user-name <your-user-name>
    ```

### Configure the AWS CLI
- Open a terminal and run the following command:

    ```bash
    aws configure
    ``` 
When prompted, enter the following details:

- **AWS Access Key ID**: Your obtained `AccessKeyId`.
- **AWS Secret Access Key**: Your obtained `SecretAccessKey`.
- **Default region name**: `us-west-1`
- **Default output format**: `json`


## 2. Update Terraform Configuration

Navigate into folder `terraform`. Modify `variables.tf` and replace placeholders with your actual values.

- **Edit the default value for AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY with your actual values  in `variables.tf` :**

```hcl
variable "AWS_ACCESS_KEY_ID" {
  description = "AWS access key ID for S3 access"
  type        = string
  sensitive   = true
  default     = ""
}

variable "AWS_SECRET_ACCESS_KEY" {
  description = "AWS secret access key for S3 access"
  type        = string
  sensitive   = true
  default     = ""
} 
```

## 3. Deploy Infrastructure with Terraform

- To start the deployment using Terraform scripts, you need to navigate to the `terraform` folder.

    ```bash
    cd terraform/
    ```

- Run the following Terraform commands:

    ```bash
    terraform init
    ```
    
    ```bash
    terraform plan -out terraform.plan
    ```

    ```bash
    terraform apply terraform.plan
    ```

- To see the EKS cluster name that was created by terraform (`<eks_cluster_name>`) run the command:

    ```bash
    terraform output eks_cluster_name
    ```




## 4. Verify Resource Deployment in AWS

After Terraform completes, verify that resources were created:

1. **Go to the [AWS Console](https://console.aws.amazon.com/)**  
2. Navigate to **EKS** → **Clusters** → **Find `<eks_cluster_name>`**  
3. Check that the resources (EKS Cluster, S3 Bucket, etc.) are created.  

- Alternatively, check via CLI:

    ```bash
    aws eks describe-cluster --name <eks_cluster_name> --region <aws_region>
    ```





## 5. Configure kubectl for EKS

1. Get the EKS cluster name:

    ```bash
    terraform output eks_cluster_name
    ```

2. Update kubeconfig for the EKS cluster:

    ```bash
    aws eks update-kubeconfig --name <eks_cluster_name> --region <region>
    ```
    
3. Create IAM Service Account

- Retrieve the **aws-account-id**:

    ```bash
    aws sts get-caller-identity --query "Account" --output text
    ```
   
- Create an IAM service account for Kafka Connect with S3 access:

    ```bash
    eksctl create iamserviceaccount --name kafka --namespace default --cluster <eks_cluster_name> --attach-policy-arn arn:aws:iam::<aws-account-id>:policy/S3SparkAccessPolicy --approve --override-existing-serviceaccounts
    ``` 
 
4. Create kubernetes confluent namespace:

    ```bash
    kubectl create namespace confluent
    ``` 

5. Switch to the project kubernetes namespace:

    ```bash
    kubectl config set-context --current --namespace confluent
    ```

6. Install Confluent for Kubernetes

- Add the Confluent for Kubernetes Helm repository:

    ```bash
    helm repo add confluentinc https://packages.confluent.io/helm
    helm repo update
    ```

- Install Confluent for Kubernetes:

    ```bash
    helm upgrade --install confluent-operator confluentinc/confluent-for-kubernetes
    ```




## 6. Configure and Use Amazon Elastic Container Registry (ECR)
Create a new ECR repository in AWS. This repository will be used to store the Docker image for your Spark application.

### Create an ECR Repositories

- To create an ECR repositories, run the following commands:

    ```bash
    aws ecr create-repository --repository-name aws-connector
    ```
    
    ```bash
    aws ecr create-repository --repository-name stream-app
    ```

### Authenticate Docker to ECR
To authenticate Docker to your ECR registry, run the following commands:

1. Retrieve the authentication password

    ```bash
    $password = aws ecr get-login-password --region <region>
    ```

2. Retrieve the **aws-account-id**

    ```bash
    aws sts get-caller-identity --query "Account" --output text
    ```

3. Authenticate Docker to ECR

    ```bash
    docker login --username AWS --password $password <aws-account-id>.dkr.ecr.<region>.amazonaws.com
    ```

## 7. Build and push Docker image:

```bash
cd connectors
```

1. ⚠️ To build the Docker image, choose the correct command based on your CPU architecture: 

    <details>
    <summary><code>Linux</code>, <code>Windows</code>, <code>&lt;Intel-based macOS&gt;</code> (<i>click to expand</i>)</summary>
    
    ```bash
    docker build -t m12_kafkastream_image .
    ```
    
    </details>
    <details>
    <summary><code>macOS</code> with <code>M1/M2/M3</code> <code>&lt;ARM-based&gt;</code>  (<i>click to expand</i>)</summary>
    
    ```bash
    docker build --platform linux/amd64 -t m12_kafkastream_image .
    ```
    </details>

2. Tag Docker Image:

    ```bash
    docker tag m12_kafkastream_image:latest <aws-account-id>.dkr.ecr.<region>.amazonaws.com/aws-connector:latest
    ```

3. Push Docker Image to ECR:

    ```bash
    docker push <aws-account-id>.dkr.ecr.<region>.amazonaws.com/aws-connector:latest
    ```   

4. Verify Image in ECR:

    ```bash
    aws ecr describe-images --repository-name aws-connector --region <region> --query 'imageDetails[?imageTags[0]==`latest`]' --output table
    ```  

## 8.  Install Confluent Platform

- Go into `root` folder. Modify the file `confluent-platform.yaml` and replace the placeholder with actual value:

    ```yaml
    image:
    application: <aws-account-id>.dkr.ecr.<region>.amazonaws.com/aws-connector:latest
    init: confluentinc/confluent-init-container:2.10.0
    dependencies:
    ```

- Install all Confluent Platform components:

    ```bash
    kubectl apply -f confluent-platform.yaml
    ```

- Install a sample producer app and topic:

    ```bash
    kubectl apply -f producer-app-data.yaml
    ```

- Installs the AWS EBS CSI driver addon to the EKS cluster.

    ```bash
    eksctl create addon  --name aws-ebs-csi-driver --cluster <eks_cluster_name> --region <region> --force
    ```

- Check that everything is deployed (all pods should be in the `Running` state and have a ready status of `1/1`):
It will take approximately **15–20 minutes** to set up all resources.

    ```bash
    kubectl get pods -o wide 
    ```

### View Control Center

- Set up port forwarding to Control Center web UI from local machine:

    <details>
    <summary><code>Linux</code>, <code>MacOS</code> (<i>click to expand</i>)</summary>

    ```bash
    kubectl port-forward controlcenter-0 9021:9021 &>/dev/null &
    ```

    </details>
    <details>
    <summary><code>Windows - [powershell]</code></code>  (<i>click to expand</i>)</summary>

    ```bash
    Start-Process powershell -WindowStyle Hidden -ArgumentList 'kubectl port-forward controlcenter-0 9021:9021 *> $null'
    ```

    </details>

- Browse to Control Center: [http://localhost:9021](http://localhost:9021)

## 9. Create a kafka topic

The topic should have at least 3 partitions because the azure blob storage has 3 partitions. Name the new topic: `expedia`.

- Create a connection for kafka:

    <details>
    <summary><code>Linux</code>, <code>MacOS</code> (<i>click to expand</i>)</summary>

    ```bash
    kubectl port-forward connect-0 8083:8083 &>/dev/null &
    ```

    </details>
    <details>
    <summary><code>Windows - [powershell]</code></code>  (<i>click to expand</i>)</summary>

    ```bash
    Start-Process powershell -WindowStyle Hidden -ArgumentList 'kubectl port-forward connect-0 8083:8083 *> $null'
    ```

    </details>

- execute below command to create Kafka topic with a name `expedia`

    ```bash
    kubectl exec kafka-0 -c kafka -- bash -c "/usr/bin/kafka-topics --create --topic expedia --replication-factor 3 --partitions 3 --bootstrap-server kafka:9092"
    ```

## 10. Upload the data files into S3 Bucket

1. Log in to [AWS Management Console](https://aws.amazon.com/console/)
2. Go to S3 => Your Bucket Name
3. You should see the upload button
5. Upload the `data` files here.
6. The folder structure should be like:
```bash
<YOUR_BUCKET_NAME_WHERE_IS_TOPIC_LOCATED>
└── topics
    └── <TOPIC_NAME>
        ├── partition=0
        │   └── example+0+0000000000.avro
        ├── partition=1
        │   └── example+1+0000000000.avro
        └── partition=2
            └── example+2+0000000000.avro
```


## 11. Upload the connector file through the API

- go into folder `terraform`, and run a command depends on your OS:

    <details>
    <summary><code>Linux</code>, <code>MacOS</code> (<i>click to expand</i>)</summary>

    ```bash
    curl -s -X POST -H "Content-Type:application/json" --data @aws-source-cc.json http://localhost:8083/connectors
    ```

    </details>
    <details>
    <summary><code>Windows - [powershell]</code>  (<i>click to expand</i>)</summary>

    ```bash
    Remove-item alias:curl
    ```

    then:

    ```bash
    curl -s -X POST -H "Content-Type:application/json" --data @aws-source-cc.json http://localhost:8083/connectors
    ```

    </details>

## 12. Verify the messages in Kafka

- Browse to Control Center: [http://localhost:9021](http://localhost:9021)
- Go into Cluster => Topics
- Choose your topic name
- In the `messages` tab you should be able to see incoming messages


## 13. Create an output kafka topic

- Create topic with 3 partitions because the topic `expedia` has 3 partitions. Name the new topic: `expedia_ext`:

    ```bash
    kubectl exec kafka-0 -c kafka -- bash -c "/usr/bin/kafka-topics --create --topic expedia_ext --replication-factor 3 --partitions 3 --bootstrap-server kafka:9092"
    ```

## 14. Deploy Stream application

1. Go into git `root` folder
2. Modify the file `/src/main.py` if requiried. (Verify the Kafka topic names)
3. ⚠️ To build the Docker image, choose the correct command based on your CPU architecture: 

    <details>
    <summary><code>Linux</code>, <code>Windows</code>, <code>&lt;Intel-based macOS&gt;</code> (<i>click to expand</i>)</summary>
    
    ```bash
    docker build -t m12_stream_image .
    ```
    
    </details>
    <details>
    <summary><code>macOS</code> with <code>M1/M2/M3</code> <code>&lt;ARM-based&gt;</code>  (<i>click to expand</i>)</summary>
    
    ```bash
    docker build --platform linux/amd64 -t m12_stream_image .
    ```
    </details>


4. Tag Docker Image:

    ```bash
    docker tag m12_stream_image:latest <aws-account-id>.dkr.ecr.<region>.amazonaws.com/stream-app:latest
    ```

5. Push Docker Image to ECR:

    ```bash
    docker push <aws-account-id>.dkr.ecr.<region>.amazonaws.com/stream-app:latest
    ```   

6. Verify Image in ECR:

    ```bash
    aws ecr describe-images --repository-name aws-connector --region <region> --query 'imageDetails[?imageTags[0]==`latest`]' --output table
    ```  
7. Deploy Stream Application into AKS

- modify the file `stream-app.yaml` (change the placeholder):

    ```yaml
    13   ⦙ ⦙ ⦙ app: kstream-app
    14   ⦙ spec:
    15   ⦙ ⦙ containers:
    16   ⦙ ⦙ ⦙ - name: kstream-app
    17   ⦙ ⦙ ⦙ ⦙ image: <aws-account-id>.dkr.ecr.<region>.amazonaws.com/stream-app:latest
    ```

- deploy stream application by command:

    ```bash
    kubectl apply -f stream-app.yaml
    ```

## 15. Verify the messages in Kafka

- Browse to Control Center: [http://localhost:9021](http://localhost:9021)
- Go into Cluster => Topics
- Choose topic name `expedia_ext`
- In the `messages` tab you should able to see messages

## 16.Visualize Data from Kafka Topic `expedia_ext` with KSQL

To work with KSQL, follow these steps:

1. Start by running the following command to access the KSQL command prompt:

    ```bash
    kubectl exec -it ksqldb-0 -- ksql
    ```

You will be redirected in KSQL command promt.

2. Create a stream from `expedia_ext` topic:

    ```sql
    CREATE STREAM expedia_stream (
        id BIGINT,
        hotel_id BIGINT,
        stay_category VARCHAR
    ) WITH (
        KAFKA_TOPIC='expedia_ext',
        VALUE_FORMAT='JSON'
    );
    ```

If successful, you should see the message: `Stream created`.

3. Create table from stream as select query:

    ```sql
    CREATE TABLE hotels_count AS
    SELECT
        stay_category,
        COUNT(hotel_id) AS hotels_amount,
        COUNT_DISTINCT(hotel_id) AS distinct_hotels
    FROM expedia_stream
    GROUP BY stay_category;
    ```

If successful, you should see the message: `Created query with ID ...`

4. Retrieve the total number of hotels (`hotel_id`) and the number of distinct hotels per category:

    ```sql
    SELECT * FROM hotels_count EMIT CHANGES;
    ```

This will return a table with results.

5. To visualize the data in the UI:

- Open Control Center [http://localhost:9021](http://localhost:9021)
- Navigate to  `Cluster` => `ksqlDB` => open the tab `Flow`

## 17. Destroy Infrastructure (Required Step)

After completing all steps, **destroy the infrastructure** to clean up all deployed resources.

⚠️ **Warning:** This action is **irreversible**. Running the command below will **delete all infrastructure components** created in previous steps.

To remove all deployed resources, run:

1. Clean Kubernetes Resources run from the git `root` folder:

    ```bash
    kubectl delete -f producer-app-data.yaml
    ```
    
    ```bash
    kubectl delete -f confluent-platform.yaml
    ```
    
    ```bash
    kubectl delete -f stream-app.yaml
    ``` 
    
    ```bash
    helm uninstall confluent-operator
    ```
    
    ```bash
    kubectl delete namespace confluent
    ```
2. Deatch  the IAM policy and service account:
- Identify entities attached to the policy:

    ```bash
    aws iam list-entities-for-policy --policy-arn arn:aws:iam::<aws-account-id>:policy/S3SparkAccessPolicy
    ```

- Detach the policy from the entity listed in the previous step.

    ```bash
    aws iam detach-role-policy --role-name <RoleName> --policy-arn arn:aws:iam::<aws-account-id>:policy/S3SparkAccessPolicy
    ```

3. Delete ECR repositories

    ```bash
    aws ecr batch-delete-image --repository-name aws-connector --image-ids imageTag=latest
    ```
    
    ```bash
    aws ecr delete-repository --repository-name aws-connector
    ```
    
    ```bash
    aws ecr batch-delete-image --repository-name stream-app --image-ids imageTag=latest
    ```
    
    ```bash
    aws ecr delete-repository --repository-name stream-app
    ```

4. Remove AWS deployed resources, run from the `terraform` folder:

    ```bash
    terraform destroy
    ```

---

## Homework Results

### Infrastructure

- **EKS Cluster**: `kafka-eks-cluster-yogk26eu`, region `us-west-1`
- **Node type**: `t3.large` (2 node groups: 2+1 nodes)
- **S3 Bucket**: `kafka-streams-yogk26eu`
- **Confluent Platform**: v7.8.0 deployed via Confluent for Kubernetes operator

All pods running after deployment:

```
NAME                         READY   STATUS
connect-0                    1/1     Running
controlcenter-0              1/1     Running
kafka-0                      1/1     Running
kafka-1                      1/1     Running
kafka-2                      1/1     Running
ksqldb-0                     1/1     Running
schemaregistry-0             1/1     Running
zookeeper-0                  1/1     Running
zookeeper-1                  1/1     Running
zookeeper-2                  1/1     Running
kstream-app-xxx              1/1     Running
```

---

### Task 3 & 4: Kafka Connect — S3 Source Connector with Data Masking

The connector reads Avro files from S3 (`topics/expedia/partition=0,1,2`) and writes records to the `expedia` Kafka topic.

**Connector configuration** (`terraform/aws-source-cc.json`):

```json
{
  "name": "expedia",
  "config": {
    "connector.class": "io.confluent.connect.s3.source.S3SourceConnector",
    "s3.bucket.name": "kafka-streams-yogk26eu",
    "s3.region": "us-west-1",
    "tasks.max": "3",
    "format.class": "io.confluent.connect.s3.format.avro.AvroFormat",
    "bootstrap.servers": "kafka:9071",
    "topics": "expedia",
    "topics.dir": "topics",
    "transforms": "MaskDateField",
    "transforms.MaskDateField.type": "org.apache.kafka.connect.transforms.MaskField$Value",
    "transforms.MaskDateField.fields": "date_time",
    "transforms.MaskDateField.replacement": "0000-00-00 00:00:00"
  }
}
```

**Data masking result** — the `date_time` field is masked on every record:

| Field | Original value | Masked value |
|---|---|---|
| `date_time` | `2015-08-18 12:37:10` | `0000-00-00 00:00:00` |

Connector status — 3/3 tasks running:

![Connector running](screenshots/Screenshot%202026-06-18%20at%2015.10.42.png)

> **Note:** The connector Docker image uses `confluentinc/kafka-connect-s3-source:3.0.11` (the `2.x` series is no longer available on Confluent Hub).

`expedia` topic in Control Center — 2,528,242 messages ingested, `date_time` field masked on every record:

![expedia topic messages with masked date_time](screenshots/Screenshot%202026-06-18%20at%2015.10.26.png)

---

### Task 5: Kafka Streams Job

The stream application (`src/main.py`) is a Faust-based Python app deployed as `kstream-app` in the cluster.

**Pipeline**: `expedia` topic → calculate stay duration → assign category → `expedia_ext` topic

**Stay category logic** (based on `srch_ci` and `srch_co` date fields):

| Duration | Category |
|---|---|
| Invalid / null / ≤ 0 days | `Erroneous data` |
| 1–4 days | `Short stay` |
| 5–10 days | `Standard stay` |
| 11–14 days | `Standard extended stay` |
| 15+ days | `Long stay` |

Each output record in `expedia_ext` carries all original fields plus the computed `stay_category`.

---

### Task 6: KSQL Data Visualization

KSQL stream and table created on top of `expedia_ext`:

```sql
CREATE STREAM expedia_stream (
    id BIGINT,
    hotel_id BIGINT,
    stay_category VARCHAR
) WITH (
    KAFKA_TOPIC='expedia_ext',
    VALUE_FORMAT='JSON'
);

CREATE TABLE hotels_count AS
SELECT
    stay_category,
    COUNT(hotel_id)          AS hotels_amount,
    COUNT_DISTINCT(hotel_id) AS distinct_hotels
FROM expedia_stream
GROUP BY stay_category;
```

**Query results** (`SELECT stay_category, hotels_amount, distinct_hotels FROM hotels_count`):

| stay_category | hotels_amount (total) | distinct_hotels |
|---|---|---|
| Short stay | 21,701 | 2,486 |
| Standard stay | 2,388 | 1,539 |
| Standard extended stay | 147 | 143 |
| Long stay | 69 | 65 |
| Erroneous data | 43 | 43 |

The table updates continuously as new records stream through.

ksqlDB Flow — stream feeding the materialized table:

![ksqlDB Flow: EXPEDIA_STREAM → HOTELS_COUNT](screenshots/Screenshot%202026-06-18%20at%2015.10.52.png)

`HOTELS_COUNT` table schema in Control Center:

![HOTELS_COUNT table schema](screenshots/Screenshot%202026-06-18%20at%2015.11.14.png)