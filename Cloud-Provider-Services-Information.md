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

### Oracle API Policy (important):

In Oracle API Platform Cloud Service, you can apply API policies to secure, limit, and route requests sent to APIs. If the API requests do not meet the API policy criteria you specify, requests to APIs are rejected. A service account contains credentials. Policies using outbound calls or routing, refer to the account to provide the necessary credentials.

Securing: Ensures that only requests that meet specific security criteria can interact with the APIs. Proper authentication is needed (config file, api keys).

Limiting: Controls how many requests you can send to the APIs within a certain amount of time. Requests must be managed to not hit the request limits, this can temporarily block your access to the API if not managed right. 
Routing: Ensures any api request is sent to the correct location. Location of requests need to be specified correctly. 

### Request Limits(get request under other):

20 per second

150 per minute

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
