# Material Database

The material database controls all data related to material management

## Schema
The schema of the adatabse![Schema picture goes here](https://github.com/PatheticApathy/CoMMS/blob/Gunth15-patch-1/MaterialMngmtDbSchema.jpg)


## Test Data Population
The material database can be populted with material using the [csv_to_material](https://github.com/PatheticApathy/CoMMS/tree/main/scripts/csv_to_material) script.
Directions on how to use it can also be found there.


## Minor notes and changes

The checkout logs not contain the amount that was checked out at that time.
Jobsites and Users have now been moved to the user database, the schema relations still apply, but exist on the API rather than the actual database.