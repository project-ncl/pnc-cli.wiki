#Build Record Set commands#
- list of commands here

###create-build-record-set###
Create a new Build Record Set in PNC which contains individual Build Records. Some functionality is missing in PNC-CLI.

#####Optional Parameters#####
- Product Milestone ID (-di / --distributed-in-product-milestone-id): ID of the ProductMilestone this BuildRecordSet was distributed in.
- Performed in Product Milestone (-pi / --performed-in-product-milestone-id): ID of the ProductMilestone this BuildRecordSet was performed in.
- Build Record IDs (-bri / --build-record-ids): Space separated list of Build Record IDs which should be members of this BuildRecordSet.

```
[[thauser] [14:40:30] ~]$pnc create-build-record-set -bri 1 2
{'build_record_ids': [1, 2],
 'distributed_in_product_milestone_id': None,
 'id': 3,
 'performed_in_product_milestone_id': None}
```

###update-build-record-set###
Update a BuildRecordSet with new values for the fields.

#####Required Parameters#####
BuildRecordSet ID: ID of the BuildRecordSet to update.

#####Optional Parameters#####
- Product Milestone ID (-di / --distributed-in-product-milestone-id): ID of the ProductMilestone this BuildRecordSet was distributed in.
- Performed in Product Milestone (-pi / --performed-in-product-milestone-id): ID of the ProductMilestone this BuildRecordSet was performed in.
- Build Record IDs (-bri / --build-record-ids): Space separated list of Build Record IDs which should be members of this BuildRecordSet.

```
[[thauser] [14:45:28] ~]$pnc update-build-record-set 3 -bri 1  
[[thauser] [14:45:31] ~]$pnc get-build-record-set 3
{'build_record_ids': [1],
 'distributed_in_product_milestone_id': None,
 'id': 3,
 'performed_in_product_milestone_id': None}
```

###delete-build-record-set###
Remove a specific BuildRecordSet.

#####Required Parameters#####
BuildRecordSet ID: ID of the BuildRecordSet to delete.

```
[[thauser] [14:46:31] ~]$pnc delete-build-record-set 3
[[thauser] [14:46:49] ~]$pnc get-build-record-set 3
2016-03-04 14:46:53,499 ERROR No BuildRecordSet with ID 3 exists.
```

###get-build-record-set###
Get a JSON payload of the specified BuildRecordSet

#####Required Parameters#####
BuildRecordSet ID: ID of the BuildRecordSet to retrieve.

```
[[thauser] [16:01:18] ~]$pnc get-build-record-set 2
{'build_record_ids': [1],
 'distributed_in_product_milestone_id': None,
 'id': 2,
 'performed_in_product_milestone_id': 1}
```

###list-build-record-sets###
List all BuildRecordSets in this PNC instance.

#####Optional Parameters#####
- Page size (-p / --page-size): The maximum amount of Build Record Sets that will be returned per "page". Default 200.
- Sort (-s / --sort): RSQL query to define the order of returned Build Record Sets
- Query (-q): RSQL query to filter returned results

```
[[thauser] [16:02:04] ~]$pnc list-build-record-sets
{'build_record_ids': [1],
 'distributed_in_product_milestone_id': 1,
 'id': 1,
 'performed_in_product_milestone_id': None}
{'build_record_ids': [1],
 'distributed_in_product_milestone_id': None,
 'id': 2,
 'performed_in_product_milestone_id': 1}
```

###list-build-record-sets-for-milestone###
List all BuildRecordSets associated with a given ProductMilestone.

#####Required Parameters#####
ProductMilestone ID: ID of the ProductMilestone to list all BuildRecordSets of. 

#####Optional Parameters#####
- Page size (-p / --page-size): The maximum amount of Build Record Sets that will be returned per "page". Default 200.
- Sort (-s / --sort): RSQL query to define the order of returned Build Record Sets
- Query (-q): RSQL query to filter returned results

```
[[thauser] [16:03:40] ~]$pnc list-build-record-sets-for-milestone 1
{'build_record_ids': [1],
 'distributed_in_product_milestone_id': None,
 'id': 2,
 'performed_in_product_milestone_id': 1}
```


###list-sets-containing-build-record###
List all BuildRecordSets containing a given BuildRecord.

#####Required Parameters#####
BuildRecord ID: ID of the BuildRecord.

#####Optional Parameters#####
- Page size (-p / --page-size): The maximum amount of Build Record Sets that will be returned per "page". Default 200.
- Sort (-s / --sort): RSQL query to define the order of returned Build Record Sets
- Query (-q): RSQL query to filter returned results

```
[[thauser] [16:34:18] ~]$pnc list-sets-containing-build-record 1
{'build_record_ids': [1],
 'distributed_in_product_milestone_id': 1,
 'id': 1,
 'performed_in_product_milestone_id': None}
{'build_record_ids': [1],
 'distributed_in_product_milestone_id': None,
 'id': 2,
 'performed_in_product_milestone_id': 1}
```