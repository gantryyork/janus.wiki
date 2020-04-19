# Concepts
Execution Modes:
* Monte Carlo - event selection based on random selection of weighted events
* Campaign - group (subset of all) selected and executed in a defined order
* Immediate - select event for execution
* Ability to schedule when these events or "on" or "off" 

Other concepts
* Queued execution dispatched to threads
* Web interface
* Resource scheduling


# Components

Scheduler component
* Selects test
* Reserves resources with Resource Reservation component
* Executes a test
** local file
** ssh
** http request
* Unreserves resources with Resource Reservation component

Resource Reservation component
* Reserves or checksout a resource that will be used in the test 


# Models

Event
* id
* order
* weight
* resource_pool1
* resource_pool2
* resource_pool3
* resource_pool4
* resource_pool5


Resource
* id
* name
* ip
* reserved
* time_reserved
* time released
* expire_time

{| class="wikitable"
|-
! Field
! Type
! Comment
|-
| id
| int
| something
|-
| name
| char
| something
|}