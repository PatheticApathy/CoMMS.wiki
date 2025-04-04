# Material Database

The material database controls all data related to material management

## Schema
The schema of the adatabse![Schema picture goes here](https://github.com/PatheticApathy/CoMMS/blob/Gunth15-patch-1/MaterialMngmtDbSchema.jpg)


## Test Data Population
The material database can be populted with material using the [csv_to_material](https://github.com/PatheticApathy/CoMMS/tree/main/scripts/csv_to_material) script.
Directions on how to use it can also be found there.

## Triggers
When materials are created, a material log will be created stating  that it was created with the time. 
Something similar is created on deletions and quantity changes.

The status changes to low stock when the the quantity goes under 30.

When a material is checked out, the last checked out date is changed.


## Minor notes and changes

The checkout logs not contain the amount that was checked out at that time.
Jobsites and Users have now been moved to the user database, the schema relations still apply, but exist on the API rather than the actual database.

Materials and checkouts now have a column for adding photos. Checkouts has picture for every check-in and every checkout. The picture of the material is changes based on these the last checkout/in. 