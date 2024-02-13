# WELCOME TO THE BUDGETCLOUD CALCULATOR DEVELOPMENT WIKI

This wiki will contain the information gathered as well the road plan to develop BudgetCloud. This document will contain the information regarding the services offered by cloud providers as well as details and versions of questions regarding the technical and non-technical form for user information gathering. Additionally, it will also include information regarding API usage and compliance with terms and conditions.

## General Roadmap
### v1
1. User Interface:
   - Design a user-friendly interface where users can input information about their business and cloud computing needs.
   - Use a combination of text fields, dropdowns, and checkboxes to collect relevant data.

2. Information Gathering:
   - Prompt users to provide key information about their business and cloud computing requirements, including:
 	- Business industry and size.
 	- Current IT infrastructure.
 	- Desired computing resources (CPU, memory, etc.).
 	- Storage requirements.
 	- Network and connectivity needs.
 	- Security and compliance requirements.
 	- Budget constraints.

 3. Algorithm for Recommendation:
   - Develop an algorithm that evaluates the user's inputs and recommends the best cloud provider based on predefined criteria.
   - Consider factors like pricing models, service offerings, scalability, and any preferences the user might have expressed.

 4. Cloud Provider APIs:
   - Integrate APIs provided by major cloud computing providers (AWS, Azure, Google Cloud, etc.) to fetch real-time pricing information.
   - Utilize APIs for services like compute resources, storage, networking, and additional services.

 5. Scalability Assessment:
   - Implement logic to assess the scalability needs of the business. This may involve asking questions about expected growth, seasonal fluctuations, and resource scaling requirements.

 6. Cost Estimation:
   - Calculate estimated costs for each cloud provider based on the user's input and the pricing information obtained from the APIs.
   - Consider different pricing models (e.g., on-demand, reserved instances, spot instances) and their impact on costs.

 7. Comparison Dashboard:
   - Display a comparison dashboard that presents the estimated costs for each cloud provider in a clear and visual format.
   - Include detailed breakdowns of costs for different services and any additional features offered by each provider.

 8. User Feedback Loop:
   - Implement a feedback loop to gather input from users on the recommended cloud provider and the accuracy of cost estimates.
   - Use feedback to continuously improve the recommendation algorithm and keep pricing information up-to-date.

 9. Educational Content:
   - Provide educational content throughout the user journey to explain key concepts and help users make informed decisions.
   - Use tooltips, pop-ups, or a help section to clarify technical terms and guide users through the process.

 13. Legal and Compliance Considerations:
   - Be aware of legal and compliance considerations, especially if dealing with sensitive information or operating in regions with specific data protection laws.

 14. Testing and Quality Assurance:
   - Conduct thorough testing to ensure the program functions correctly, provides accurate recommendations, and offers a positive user experience.
   - Test different scenarios and edge cases to identify and address potential issues.

 15. Documentation and Support:
   - Provide comprehensive documentation to guide users through the program's functionalities.
   - Offer support channels, such as chat or email, to assist users with any questions or issues they may encounter.

## Cloud Services by provider (IaaS)

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-57c0dc57-7fff-f365-c5b8-333f7d3017c4"><p dir="ltr" style="line-height:1.38;text-align: center;margin-top:12pt;margin-bottom:12pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Cloud Services Comparison</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
Category | AWS | Azure | Google Cloud | Oracle Cloud
-- | -- | -- | -- | --
Compute | - EC2 - Lambda - Elastic Beanstalk - ECS | - Azure Virtual Machines - Azure Kubernetes Service (AKS) - Azure Functions - Azure App Service | - Compute Engine - Google Kubernetes Engine (GKE) - App Engine - Cloud Functions | - Oracle Cloud VMs - Oracle Cloud Bare Metal Instances - Oracle Container Engine for Kubernetes - Oracle Functions
Storage | - S3 - EBS - Elastic File System - Glacier | - Azure Blob Storage - Azure File Storage - Azure Queue Storage - Azure Table Storage | - Google Cloud Storage - Persistent Disk - Filestore - Local SSD | - Oracle Cloud Object Storage - Oracle Cloud Block Volumes - Oracle Cloud File Storage - Oracle Archive Storage
Databases | - RDS-PostgreSQL-NoSQL - DynamoDB - ElastiCache - Aurora | - Azure SQL Database - Azure Cosmos DB - Azure Database for MySQL- NoSQL - Azure Database for PostgreSQL | - Cloud SQL - Cloud Spanner - Cloud Bigtable - Firestore | - Oracle Autonomous Database - Oracle Exadata Cloud Service - Oracle MySQL Database Service - Oracle NoSQL Database Cloud Service
Networking | - VPC - Route 53 - CloudFront - Direct Connect | - Azure CDN- Azure Virtual Network - Azure DNS - Azure ExpressRoute | - Google Cloud DNS - Cloud Load Balancing - Cloud CDN - Cloud Interconnect- Virtual Private Cloud (VPC) | - Oracle Virtual Cloud Network (VCN) - Oracle FastConnect - Oracle Cloud Load Balancer - Oracle DNS

</div></b><!--EndFragment-->
</body>
</html>



