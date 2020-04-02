
# WHAT ARE WE LAUNCHING?
* WHAT ARE WE LAUNCHING?
•	CL SMB CBB Orders in WA & CO | Suppress Bundle + Display internet Only

Description: Troubleshooting the Buyflow for Pure Business Internet Offers in WA (Washington) and CO (Colorado). PPO should be suppressing bundle offers and displaying internet-only offers. Lead developer will apply logic for required changes.

•	STI VoIP Not Supported | Issue with OCE Automation

Description: OCE automation has disqualified recent orders. Product Oder numbers are: 10-1934-9212 and 
10-1966-1688 VoIP Not Supported on Selected Internet Speed. Update to working service conflicts as a message to agents.

•	CL Verifying Matching Address Returns in CL Footprint

Description: We need to confirm that addresses in the CL footprint are serviceable. We will be adding a new call into the downstream calls when qualifying for an address for service. The intent of this is to be able to determine if the address should be serviced by CenturyLink and just not built in the system or confirmation that it is not CenturyLink territory.

**Release page : https://centerfieldmedia.atlassian.net/projects/CF/versions/19280/tab/release-report-all-issues**

## SOFTWARE APPLICATION/SYSTEM INTER DEPENDENCIES
* <Identify the interdependent system> AOP, Product Search & Order Processing 

**Potential Impact**<Identify the potential impact. Potential impacts may be to the system, process, or its inputs and outputs including updates, reports, replication, performance, etc. > Main functionality of AOP will be impacted

**Person to Notify** <Identify the person to notify of the planned installation> Ervin (Already done)

**Notification Date**<Document the date > 4/2

**Resources:**
* Product : Aniketh/Rakesh
* Dev: Erik Estrada, 
* QA: Eugene
* DW : N/A (No orders will be placed)

### Readiness  Checklist : 
* Code Reviews : Yes 
* Unit Testing: Yes 
* Integration testing: AOP Smoke test done 
* QA sign off : Yes 
* Any training materials required:N/A

* **Deployment Time & Plan**: 10pm 

** Risks**: Agents will not be able to process orders **

* **Rollback Plan**: Rollback to master version 

* **Post Deployment Monitoring**: Erik will be covering it 
