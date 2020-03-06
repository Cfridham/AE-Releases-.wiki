
# WHAT ARE WE LAUNCHING?
* RCC Disclosures 
* Drivers License Option
* Qology in script(ATT)
* Error on moving orders 

**Release page : https://centerfieldmedia.atlassian.net/projects/CF/versions/19261/tab/release-report-all-issues

## SOFTWARE APPLICATION/SYSTEM INTER DEPENDENCIES
* <Identify the interdependent system> AOP, Product Search & Order Processing

**Potential Impact**<Identify the potential impact> Agents will be able to process orders 

**Person to Notify** <Identify the person to notify of the planned installation> Business -Already done - Ridham 

**Notification Date**<Document the date > 3/4/2020

**Resources:**
* Product : Aniketh/Rakesh
* Dev: Erik
* QA: Eugene
* DW : N/a

### Readiness  Checklist : 
* Code Reviews : Yes 
* Unit Testing: Yes 
* Integration testing: Yes
* QA sign off : Yes 
* Any training materials required: Yes sent out already- Ridham 

* **Deployment Time & Plan**: 
10 pm on 3/5/2020
https://github.com/centerfieldmedia/Centerfield.AOP/tree/rc-1.26.0-cl_disclosures_send_error
https://github.com/centerfieldmedia/Centerfield.Nova.Services/tree/rc-1.26.0-cl_disclosures


** Risks**: Agents will not be able to process orders **

* **Rollback Plan**: Rollback to master version 

* **Post Deployment Monitoring**: Erik will monitor if agents are able to process the orders .
