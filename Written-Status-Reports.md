This page of the Wiki contains written status reports for CMSI 402.
# Written Status Report 1
## General Information
* Name: Edward Bramanti
* Project Name: Ricetta
* Date: March 4, 2015
* Period Covered: 2/25-3/4

##Accomplishments Since Last Report
* Fixed problems with unit testing suite, now able to make API calls to verify the API is validating input properly
* Cleanup of database after each unit test now occurs (thanks to node-neo4j)
* Implemented more validation checks into user accounts
* Added database initialization to prepare for future Recipe Curator
* Added functionality to Makefile to create ease of workflow

##Scheduled Tasks to be Done
* Finish up validation for signup and login
* Start setting up service and query layer for recipe CRUD operations
* Fix Frisby async issues
* Set up remote database server for Neo4j testing

##Risks/Concerns/Problems
* Frisby async issues may be unavoidable, and may force me to switch to a different framework
* Have a lot of interviews for jobs and a test on Monday, may not be able to meet signup/login completion goal in SDP
* Need to continue upgrading data models that I've made so that it creates less problems when implementing in the query layer