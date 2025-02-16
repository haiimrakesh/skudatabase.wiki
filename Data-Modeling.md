# Entity Relationships and Data structure

The SKU is made up of SKU Parts (Things like color/size etc...) each needing some space and characteristics of its own. The SKU itself will need some configuration of its own consisting of the SKU Parts it is made of, the order in which they appear in the SKU and the overall standard length among other things. To capture all the necessary information the models for this project are explained as below. 

## Configuration
The below models represents the data structure required to capture the configuration information

### SKU Config
| Field | DataType | Description |
| --- | --- | --- |
| Id | `Int` | A unique integer that identifies the SKU configuration |
| Name | `String` | A text that identifies the SKU by name. This need not be unique but, can't be empty |
| Length | `Int`| A integer field represents the overall length of the SKU. All the SKU Parts combined together should equal the length of the SKU for the SKU to be `Active` |
| Status | `SKU Config Status` | Represents the current status of the configuration |
| Description | `String` | A text that describes the SKU Configuration for the user. can be empty (optional) |

### SKU Part Sequence
| Field | DataType | Description |
| --- | --- | --- |
| Id | `Int` | A unique integer that identifies the SKU configuration sequence |
| SKUPartConfigId | `Int` | Id of the SKU Part Config |
| SKUConfigId | `Int` | Id of the SKU Configuration |
| Sequence | `Int` | Order of the SKU Part Sequence as it should appear in the SKU |

### SKU Part Config
| Field | DataType | Description |
| --- | --- | --- |
| Id | `Int` | A unique integer that identifies the SKU Part configuration |
| Name | `String` | A text that identifies the SKU by name. This need not be unique but, can't be empty |
| Length | `Int` | Length of the SKU Part Entry. It has to be between 1 to 5 |
| GenericName | `String` | Value that represents the default max. ex 'zz' for a 2 digit alpha numeric SKU part should be 'Unknown' |
| IsAlphanumeric | `bool` | Indicates if the SKU Part should include Alphabets or just numbers |
| IsCasesensitive | `bool` | Indicates if the SKU Part values should be validated for case sensitivity during creation |
| AllowPreceedingZero | `bool` | Indicates if the SKU Part values can start with a zero. |
| RestrictConflictingLettersAndCharacters | `bool` | Indicates if the SKU Part values should allow conflicting characters (Zero vs O, One 1 vs L) should be allowed.|
| IncludeSpacerAtTheEnd | `bool` | Indicates if the SKU Part Entry should include a Hyphen '-' at the end of the part value entry |
| SKUConfigId | `Int` | Id of the SKU Part Config |
| Status | `SKU Config Status` | Represents the current status of the configuration |
| Description | `String` | text describing about the SKU Part |

### SKU Config Status (Enumeration)
| Name | Description | Restrictions |
| --- |--- |---|
| `Draft` | States that the configuration is still being updated | The actual data (SKU) can't be created when the status is in `Draft` |
| `Active` | States that the configuration is being actively used to create SKU Data | Edit/Delete is restricted. Value (SKU) can be added . A new version of the SKU Config can be created, cloning from the current one to make any edits. |
| `Discontinued` | States that the configuration is discontinued/retired | Only Delete is allowed |

## Actual Data
The below models represents the data structure required to capture the actual SKU Information.

### SKU Part Values
Represents the entries against an active SKU Part ex. Colors include 'RD: Red','BL:Blue','GR: Green' etc...

| Name | Description | Restrictions |
| --- |--- |---|
| Id | `Int` | Integer that uniquely identifies the SKU Part Entry |
| UniqueCode | `String` | Text that is unique for the current SKU Configuration |
| Name | `String` | Text that describes the current SKU Part Entry. Ex. Color/Size/Code etc... |
| SKUPartConfigId | `Int` | Id relating this entry to SKU Part Configuration |


### SKU
Represents the actual SKU codes that represents a real world product ex. USPLO-TM-RD-PL represents US Polo Medium Size Red color T-Shirt in Plain (no designs)

| Name | Description | Restrictions |
| --- |--- |---|
| Id | `Int` | Integer that uniquely identifies the SKU Entry |
| SKUCode | `String` | Unique text within the SKU Config that represents a real world item |
| Image | `byte[]` | byte array representing the image of a product for reference |
| SKUConfigId | `Int` | Id of the SKU Part Config |
