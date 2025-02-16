# Entity Relationships and Data structure

The SKU is made up of SKU Parts (Things like color/size etc...) each needing some space and characteristics of its own. The SKU itself will need some configuration of its own consisting of the SKU Parts it is made of, the order in which they appear in the SKU and the overall standard length among other things. To capture all the necessary information the models for this project are explained as below. 

## Configuration
The below models represents the data structure required to capture the configuration information

### SKU Config
### SKU Part Sequence
### SKU Part Config
### SKU Config Status
This is an enumeration representing the status of the configuration entities
| Name | Description | Restrictions |
| --- |--- |---|
| `Draft` | States that the configuration is still being updated | The actual data can't be created when the status is in `Draft` |
| `Active` | States that the configuration is being actively used to create SKU Data | Not allowed to edit or delete the configuration. We will have to first bring it back to `Draft` to be able to make any edits. |
| `Discontinued` | States that the configuration is discontinued/retired | Edit or status change is restricted. Only Delete is allowed |


## Actual Data
The below models represents the data structure required to capture the actual SKU Information.

### SKU Part Values
### SKU

