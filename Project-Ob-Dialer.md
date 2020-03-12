
# WHAT ARE WE LAUNCHING?
**Release 1**
 Release page : https://centerfieldmedia.atlassian.net/projects/CF/versions/19262/tab/release-report-all-issues
- SCB phase 3 stories 
- Ob validation 



## SOFTWARE APPLICATION/SYSTEM INTER DEPENDENCIES
* <Identify the interdependent system> SCB, OB validation & TR

**Potential Impact**<Identify the potential impact. Increase in SCB accuracy  

**Person to Notify** <Identify the person to notify of the planned installation> Ervin & Leadership

**Notification Date**<Document the date > 

**Resources:**
* Product : Aniketh 
* Dev: Oscar
* QA: Snita
* DW : Sai

### Readiness  Checklist : 
* Code Reviews : Yes 
* Unit Testing: yes 
* Integration testing: Yes 
* QA sign off : Yes 
* Any training materials required: N/A

* **Deployment Time & Plan**: 
* Deploy Centerfield.OutboundValidation.WebAPI to production and monitor logs (daytime) release-1.1.0
* DW team to fill table
* Deploy Centerfield.SCB.WebAPI to production and monitor logs (daytime) release-1.2.0
* Deploy TaskRouter.Consumer to production and monitor logs (daytime) release-1.26.0.0-scb-phase3
* Deploy TaskRouter WebAPI to production and monitor logs (daytime) release-1.26.0.0-scb-phase3


** Risks**: Agents will not be able to process orders ** Unable to schedule callbacks

* **Rollback Plan**: Rollback to master version 

* **Post Deployment Monitoring**: 
Oscar/henry  will monitor Kabana logs 