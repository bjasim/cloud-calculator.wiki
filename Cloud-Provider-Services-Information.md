##  Following page will provide information for each services by providers, which are used to generate final architectures.

#  Amazon AWS
* More information here

#  Microsoft Azure
* More information here

#  Oracle Cloud Infrastructure (OCI)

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
in the software.

# Google Cloud Platform (GCI)
* More information here
