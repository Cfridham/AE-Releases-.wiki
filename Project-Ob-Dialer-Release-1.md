
# WHAT ARE WE LAUNCHING?
- SCB phase 3 stories 
- Ob validation 

**Release page : https://centerfieldmedia.atlassian.net/projects/CF/versions/19262/tab/release-report-all-issues

## SOFTWARE APPLICATION/SYSTEM INTER DEPENDENCIES
* <Identify the interdependent system> 

**Potential Impact**<Identify the potential impact. 

**Person to Notify** <Identify the person to notify of the planned installation> 

**Notification Date**<Document the date > 

**Resources:**
* Product : 
* Dev: 
* QA: 
* DW : 

### Readiness  Checklist : 
* Code Reviews : 
* Unit Testing: 
* Integration testing: 
* QA sign off : 
* Any training materials required:

* **Deployment Time & Plan**: 
* Deploy Centerfield.OutboundValidation.WebAPI to production and monitor logs (daytime) release-1.1.0
* DW team to fill table
* Deploy Centerfield.SCB.WebAPI to production and monitor logs (daytime) release-1.2.0
* Deploy TaskRouter.Consumer to production and monitor logs (daytime) release-1.26.0.0-scb-phase3
* Deploy TaskRouter WebAPI to production and monitor logs (daytime) release-1.26.0.0-scb-phase3
* Deploy AOP to UAT and monitor rc-1.26.0-prepaid_offers-send_error (CL changes to UAT)
* Deploy AC to UAT and monitor release-1.24.0-scbphase3-senderr
* Deploy AC to production (after a few days in UAT) release-1.24.0-scbphase3-senderr


** Risks**: Agents will not be able to process orders **

* **Rollback Plan**: Rollback to master version 

* **Post Deployment Monitoring**: 
