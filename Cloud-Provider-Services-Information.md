##  Following page will provide information for each services by providers, which are used to generate final architectures.

# Google Cloud Platform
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
 
# Amazon Web Services
For BudgetCloud, we used the AWS Pricing API to fetch current aws prices for cloud services like EC2, S3, DynamoDB, SQL, EFS, EBS, VPC, etc. 


### API Documentation

- [AWS Price List Service API](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/price-changes.html)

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
#  Microsoft Azure
* More information here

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