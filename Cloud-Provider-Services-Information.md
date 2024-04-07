##  Following page will provide information for each services by providers, which are used to generate final architectures.

# Google Cloud Platform

![Screenshot 2024-01-31 203029](https://github.com/bjasim/cloud-calculator/assets/75142758/0734e6eb-9ac7-44f5-9717-61650c94e74a)

1. Compute (VM)
A summary of various GCP VM Machine family and series:
* 	General purpose: Best-Price best price-performance ratio for a variety of workloads.
*	Storage-optimized: best for workloads that are low in core usage and high in storage density.
*	Compute-optimized: highest performance per core on Compute Engine and optimized for compute-intensive workloads.
*	Memory-optimized: ideal for memory-intensive workloads, offering more memory per core than other machine families, with up to 12 TB of memory.
*	Accelerator-optimized: ideal for massively parallelized Compute Unified Device Architecture (CUDA) compute workloads, such as machine learning (ML) and high performance computing (HPC). This family is the best option for workloads that require GPUs.

1.1 Overview and categorization
*	Machine family: A curated set of processor and hardware configurations optimized for specific workloads. When you create a VM, you choose a predefined or custom machine type from your preferred machine family.
*	Machine series: Machine families are further classified by series and generation. For example, the N1 series within the general-purpose machine family is the older version of the N2 series. A higher generation or series number usually indicates newer underlying CPU platforms or technologies. For example, the M3 series is the newer generation of the M2 series.
*	Machine type: Every machine series has predefined machine types that provide a set of resources for your VM

![Screenshot 2024-01-31 204317](https://github.com/bjasim/cloud-calculator/assets/75142758/fea25b6c-97d1-4cb9-908a-636946e5704a)


![Screenshot 2024-01-31 204407](https://github.com/bjasim/cloud-calculator/assets/75142758/20dacea7-f748-4fce-8317-decd8aa297ef)

1.2 Pricing for machine types 

Reference the website ; https://cloud.google.com/compute/vm-instance-pricing. This provides all the information regarding pricing for the different instances. The prices can be adjusted accordingly based on hourly or monthly.


2.0 Storage

2.1 Google Cloud Storage (Object Storage)
* Pay as you go
* **Nearline Storage**:  Nearline storage is a low-cost, highly durable storage service for storing infrequently accessed data. Nearline storage is ideal for data you plan to read or modify on average once per month or less
* **Standard Storage**: Frequently Standard storage is best for data that is frequently accessed ("hot" data) and/or stored for only brief periods of time.
* **Coldline Storage**: Coldline storage is a very-low-cost, highly durable storage service for storing infrequently accessed data. Coldline storage is a better choice than Standard storage or Nearline storage in scenarios where slightly lower availability, a 90-day minimum storage duration, and higher costs for data access are acceptable trade-off. Coldline storage is ideal for data you plan to read or modify at most once a quarter
* **Cold**: Rarely accessed data, very low storage cost, higher access fees.
* **Archive**: Long-term storage, lowest cost, highest access fees.

**This table shows the price of only NA region**


![Screenshot 2024-02-05 165302](https://github.com/bjasim/cloud-calculator/assets/75142758/bfdf3b65-cb7c-40d4-b2fe-738838767615)

2.2 GCP Filestore
* Filestore pricing is based on 3 things
* Service Tier : The tier of the storage instance like , Basic HDD(Basic), Basic SSD(Premium), Zonal (high scale) and Enterprise
2.2.1 Transactions and data transfer
**Following price is based on Toronto region on a monthly basis**

![Screenshot 2024-02-05 180618](https://github.com/bjasim/cloud-calculator/assets/75142758/f5a69c99-73b1-4313-b1f4-4d2b37f717bd)

**based on US-central**

![Screenshot 2024-02-05 180759](https://github.com/bjasim/cloud-calculator/assets/75142758/e292d592-04a7-41a6-97b0-72de84ae00cd)

3.Databases

3.1 Services
* **Cloud SQL for MySQL**: Fully managed mySQL database hosted in the cloud with automatic backups, patch management and high availability
* **Cloud SQL for PostgreSQL** : Same functionality but in PostgreSQL
* **Cloud SQL for SQL Server**: Same functionality but using SQL Server

There are 2 types of database services:
* Cloud SQL Enterprise: Best for general purpose workloads
* Cloud SQL Enterprise Plus: Best for high performance workloads 

Pricing is based on:
* Database Compute power : Per vCpu/Hour
* Database Memory: Gb/hour
* Storage -SSD : Gb/Month


4. Network

4.1 Services 
*Cloud DNS:
*Cloud CDN (Content Delivery Network)
* Auto Scaling and Load Balancing: 

# Amazon Web Services
For BudgetCloud, we used the AWS Pricing API to fetch current aws prices for cloud services like EC2, S3, DynamoDB, SQL, EFS, EBS, VPC, etc. 


### API Documentation

- [AWS Price List Service API](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/price-changes.html)

* Basic HDD/SSD: Basic-tier Filestore instances are suitable for file sharing, software development, and use with GKE workloads. You can choose either HDD or SSD for storing data, with SSD offering greater performance at a higher cost.
* Zonial: 
* Enterprise: Enterprise instances are designed for enterprise-grade network file system (NFS) workloads, critical applications such as SAP, and GKE workloads. It supports regional high availability and data replication over multiple zones for resilience within a region.


### Sample Pricing API Request with Boto3

To use the Pricing API, you can incorporate the AWS SDK for Python, Boto3. Here's an example that fetches the pricing information for EC2 instances:

```python
import boto3
import json

client = boto3.client('pricing', region_name='us-east-1')

response = client.get_products(
    ServiceCode='AmazonEC2',
    Filters=[
        {'Type': 'TERM_MATCH', 'Field': 'instanceType', 'Value': 'm5.large'},
        {'Type': 'TERM_MATCH', 'Field': 'operatingSystem', 'Value': 'Linux'}
    ],
    MaxResults=10
)
pass
pricing_data = json.loads(response['PriceList'][0])
print(json.dumps(pricing_data, indent=4))
```

### AWS SDKs
AWS SDKs are available for various programming languages and platforms, allowing developers to interact with AWS services programmatically. These SDKs handle low-level details like authentication, retry logic, and error handling.

* Python (Boto3): [Boto3 Doumentation](https://aws.amazon.com/sdk-for-python/) - This is what we used for our project
* JavaScript (AWS SDK for JavaScript): [AWS SDK for JavaScript Documentation](https://docs.aws.amazon.com/sdk-for-javascript/index.html)
* Java (AWS SDK for Java): [AWS SDK for Java Documentation](https://docs.aws.amazon.com/sdk-for-java/index.html)
### Requirements
* We need to create an IAM user and attach a policy called AWSPriceListServiceFullAccess
* Configure this IAM user in the SDK kit during in the development/production setup to allow making API calls to the price list API
### Notes
* Make sure to keep the AWS user credential safe and secure where no one can access them
* If the user credentials expires, we need to update the SDK/production server with new credentials

# Microsoft Azure

Azure is Microsoft's cloud computing platform, offering a range of services for building, testing, deploying, and managing applications and services through Microsoft-managed data centers.

## Compute Services
- **Azure Virtual Machines (VMs)**: Scalable on-demand VMs for a variety of applications.
- **Azure App Services**: Platform for hosting web applications, RESTful APIs, and mobile back ends.
- **Azure Functions**: Serverless compute service for running event-driven code without provisioning or managing servers.

## Storage Solutions
- **Azure Blob Storage**: Object storage for storing large amounts of unstructured data.
- **Azure File Storage**: Managed file shares for cloud or on-premises access.
- **Azure Table Storage**: NoSQL store for schemaless storage of structured data.
- **Azure Queue Storage**: Messaging queue for reliable communications between application components.

## Networking
- **Azure Virtual Network**: Provision private networks and connect to on-premises datacenters.
- **Azure Load Balancer**: High-performance and low-latency layer 4 load balancing.
- **Azure Content Delivery Network (CDN)**: Secure and reliable global content delivery network.

## Databases
- **Azure SQL Database**: Fully managed relational database with auto-scale and integrated intelligence.
- **Azure Cosmos DB**: Globally distributed, multi-model database service for NoSQL solutions.

## AI and Machine Learning
- **Azure Machine Learning**: Cloud service for training, deploying, and managing machine learning models.
- **Azure Cognitive Services**: APIs and services for AI-powered insights to build intelligent applications.

## Development and Management Tools
- **Azure DevOps**: Suite of development collaboration tools including Azure Repos, Azure Pipelines, and Azure Boards.
- **Azure Portal**: Web-based user interface for managing Azure resources.
- **Azure CLI and PowerShell**: Command-line tools for managing Azure resources.

## Security and Compliance
- **Azure Security Center**: Unified security management system providing advanced threat protection.
- **Azure Compliance**: Comprehensive set of compliance standards and certifications.

## Documentation and Support
- Comprehensive resources, guides, tutorials, and reference documentation for all Azure services.
  [Official Azure Documentation](https://docs.microsoft.com/en-us/azure/)

## Pricing and Cost Management
- Tools and resources to estimate and manage Azure expenses efficiently.
  [Azure Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/)

## API Documentation
- Detailed API documentation for developers to integrate and manage Azure services.
  [Azure API Documentation](https://docs.microsoft.com/en-us/azure/?product=all)

#  Oracle Cloud Infrastructure (OCI)

### How to build the Oracle architecture that BudgetCloud generates:

1. Once a user selects options within BudgetCloud they will be presented with Oracle and other cloud service configurations.
2. Open https://www.oracle.com/ca-en/cloud/price-list/ and go to cloud cost estimator.
3. Make note of the SKUs provided to you in the generated Oracle cloud service configuration.
4. In the cost estimator "Add configurations" and use "Advanced Search" to enter each SKU and fine tune as needed.

*note* Cloud Service Configuration:
This term can be used to describe the specific set of services (including their SKUs or equivalent identifiers) selected for a particular cloud provider. It reflects the choices made in terms of compute instances, network setup, database services, and storage options based on the user's input and the pricing information retrieved via API calls.

### OCI service price list:
https://www.oracle.com/ca-en/cloud/price-list/

### Pricing API:
https://apexapps.oracle.com/pls/apex/cetools/api/v1/products/

More API Information:

https://docs.oracle.com/en-us/iaas/Content/Billing/Tasks/signingup_topic-Estimating_Costs.htm#accessing_list_pricing

Sample Response:

     {
         "items": [
             {
                 "partNumber": "B88298",
                 "displayName": "Oracle WebCenter Portal Cloud Service",
                 "metricName": "OCPU Per Hour",
                 "serviceCategory": "WebCenter Portal",
                 "prices": [
                     {
                         "currencyCode": "USD",
                         "prices": [
                             {
                                 "model": "PAY_AS_YOU_GO",
                                 "value": 0.7742
                             }
                         ]
                     }
                 ]
             }
         ]
     }:

### Consistent pricing and availability across all regions:

Each Oracle Cloud region offers a consistent set of more than 100 cloud services designed to run any application and they 
provide consistent pricing in every region worldwide while other cloud providers charge a varying amount, depending on the region. 
https://www.oracle.com/cloud/economics/. Here is a graph to display the consistent pricing in different regions compared to other providers. 

![image](https://github.com/bjasim/cloud-calculator/assets/31862674/e924477e-4b44-45c4-af44-a848570bac0c)

### Compute Instance Differences:

E3 Series
Use Cases: Suitable for a broad range of general computing needs, including web and application servers.

E4 Series
Use Cases: Ideal for data-intensive applications that can benefit from higher core counts, such as batch processing, medium-sized databases, and enterprise applications.
  
E5 Series
Use Cases: Targeted at demanding workloads such as large-scale databases, in-memory databases, big data analytics, and high-performance computing (HPC) applications.

### Request Limits(get request under other):

20 per second

150 per minute

### OCI-Python-SDK:
https://github.com/oracle/oci-python-sdk/tree/master

### From github, python oci sdk example for api test:
https://github.com/oracle/oci-python-sdk/blob/master/scripts/wercker_validate.py

     from cryptography.hazmat.backends import default_backend
     from cryptography.hazmat.primitives import serialization
     from cryptography.hazmat.primitives.asymmetric import rsa
     from oci.exceptions import ServiceError

     import oci

     key = rsa.generate_private_key(
	     public_exponent=65537,
	     key_size=2048,
	     backend=default_backend()
     )

     key_content = key.private_bytes(
	     encoding=serialization.Encoding.PEM,
	     format=serialization.PrivateFormat.TraditionalOpenSSL,
	     encryption_algorithm=serialization.NoEncryption()
     )

     config = {
	     'log_requests': True,
	     'region': 'us-ashburn-1',
	     'tenancy': 'ocidv1:tenancy:oc1:phx:1111111111111:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa',
	     'user': 'ocid1.user.oc1..aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa',
	     'key_content': key_content,
	     'fingerprint': '00:00:00:00:00:00:00:00:00:00:00:00:00:00:00:00'
     }

     identity_client = oci.identity.IdentityClient(config)
     try:
	     identity_client.list_regions()
     except ServiceError:
	     # We expect a service error here because we sent dummy auth information
	     Pass

### MIT License for python oci-sdk:

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to
deal in the Software without restriction, including without limitation the
rights to use, copy, modify, merge, publish, distribute, sublicense, and/or
sell copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

the software is provided "as is", without warranty of any kind, express or
implied, including but not limited to the warranties of merchantability,
fitness for a particular purpose and noninfringement. in no event shall the
authors or copyright holders be liable for any claim, damages or other
liability, whether in an action of contract, tort or otherwise, arising
from, out of or in connection with the software or the use or other dealings
in the software.``````````