## The following page will provide insights into the decision making process behind the user form for information gathering. The document will contain different version of the _techical_ user form.

### v1.
Technical Form:
1. Overall
Question: "Can you describe the size of your business and the industry you operate in?"
Small Business / Startup (e.g., small websites, personal projects)
Medium-Sized Business (e.g., e-commerce, business applications)
Large Enterprise (e.g., large databases, high-traffic applications)
Creative and Digital Agencies (e.g., Multimedia campaigns, creative content development)
Healthcare, Education, and Non-Profit Organizations (e.g., Patient data systems, online educational platforms)
2.  Compute Type:
How many users do you expect to have accessing your services simultaneously?
	( Example ): Drop down
* 1 vCPU  - 2 RAM ( Standard) 
* 2 vCPU  - 4 RAM ( Standard) 
* 4 vCPU  - 16 RAM ( Standard) 
* 8 vCPU  - 32 RAM ( Standard) 
3.	Database Type:
Question: "What type of database services are you looking for?"Relational (SQL)
* NoSQL
* PostgreSQL
* SQL
* No database is required
4.	Database Scale:
Question: "What is the expected size of your database?"
* Small (under 1 TB)
Reference Q1 & 2, or 6 & 11??
* Medium (1-10 TB)
Reference Q1 & 2, or 6 & 11??
* Large (10-100 TB)
Reference Q1 & 2, or 6 & 11??
* Very large (over 100 TB)
Reference Q1 & 2, or 6 & 11??
* Not sure/No specific requirements (Standard)
Reference Q1 & 2, or 6 & 11??
5.	Storage Type:
Question: "Which type of cloud storage do you require?"
* Object storage (), can accessed online on the web
* File storage (EFS, Elastic File Storage)
* Block storage. (EBS)
* No Storage Required
Question: "Expected size of the storage you need”
* 10 - 100 GB
* 100 GB - 1 TB
* 1 TB - 10 TB
* Over 10 TB
6. 	Question: "Which type of storage do you require?"
High Volume Storage (e.g., for large-scale data storage needs)
Fast Access Storage (e.g., for real-time data access and high-performance computing)
Regular Backup and Recovery (e.g., for ongoing data protection and disaster recovery)
Archiving and Compliance (e.g., for long-term data retention, legal, and regulatory compliance)
No Specific Requirements (standard storage options are sufficient)
No Storage Required
7.	Networking Performance:
Question: "What level of network performance do you require?"
Basic (for small scale, internal use)
Standard (for moderate traffic)
High (for large scale, external-facing applications)
Very high (for critical, high-traffic applications)
8.	Networking Features:
Question: "Which networking features are important for your project?"
Load balancing
VPN connections
Content Delivery Network (CDN)
Direct connection to on-premises

9.	Security and Compliance:

Question: "What level of security and compliance do you require for your networking solutions?"
Standard (basic encryption and security)
Enhanced (compliance with industry standards)
High (regulated industries, sensitive data)
Custom (specific, high-level security requirements)

10.	Scalability Needs:

Question: "How important is scalability for your cloud services?"
Not important
Somewhat important
Very important
Essential
11.	Budget Considerations:
Question: "What is your estimated monthly budget for cloud services?"
Less than $500
$500 to $2000
$2000 to $5000
More than $5000	

_**Additional Questions to consider:**_

How much memory (RAM) do you need for the virtual machines:
1. Up to 4GB -Simple web app type with low to moderate traffic
1. 4-16 GB- applications with moderate user base and data processing
1. More than 16GB- Scientific simulations/Calculations, rendering or other resource intensive computing.

What networking requirement do you have?:
1. Basic Networking for (Personal Blog or Portfolio) –Working with a basic VPC is enough
1. Load Balancing for Distributing traffic -(E-commerce website)
1. Private Network (VPN) for secure connections-(Corporate Intranet, or ERP systems)-- Ideal for confidential information and secure data access

How many relational Databases do you plan to deploy to cloud?
1. Single Relational Database
1. Multiple Databases with moderate complexity
1. Complex Database with high performance needs

What is the expected volume in terms of database transactions (Read/Write)?
Basic Transaction Volume- <300 transactions per second-Personal Blog/Portfolio
Moderate Transaction Volume:300-3000 transactions per second-Ecommerce website
High Transaction Volume: 3000+ Transactions per second –High frequency trading platform.

