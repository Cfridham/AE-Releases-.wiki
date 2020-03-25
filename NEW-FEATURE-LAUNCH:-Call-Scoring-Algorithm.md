
# WHAT ARE WE LAUNCHING?
* Call Scoring Algorithm

## SOFTWARE APPLICATION/SYSTEM INTER DEPENDENCIES
* <Identify the interdependent system> TR, DE, RingCenter, Druid, Management 

**Release 1: Push Call Scoring API  & RC consumer API to see cache is populating with Keywords. 
**Release 2: Push DE Gateway


**Potential Impact**<Identify the potential impact. Potential impacts may be to the system, process, or its inputs and outputs including updates, reports, replication, performance, etc. > 

**Person to Notify** <Identify the person to notify of the planned installation> Ervin & leadership

**Notification Date**<Document the date > 3/11, 3/25

**Resources:**
* Product : Aniketh/Rakesh
* Dev:  Connor 
* QA:  Eugene 
* DW : Sai 

### Readiness  Checklist : 
* Code Reviews : Yes 
* Unit Testing: Yes 
* Integration testing:  
* QA sign off : Yes
* Any training materials required:N/A

* **Deployment Time & Plan**: Release 1 : 3/12/20 at 10 am 
                              Release 2: 3/24/20 at 10 pm

** Risks**: ** negligible, as the code change was just to add another value to call context

* **Rollback Plan**: Rollback to master version 
* Rolled back RC consumer 

* **Post Deployment Monitoring**: Connor will see if call session cache entries contain the new field
