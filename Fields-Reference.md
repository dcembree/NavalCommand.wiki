The following outlines the fields accepted by the POST and PUT requests.
***

* Id

Only accepted by PUT requests (and is required), and it must match the Id value URL in the URL being called (e.g. /api/VesselsApi/1)
***
* Name

**Required**. Can be anything, up to 50 characters long.
***
* VesselClass

The ship class, such as Destroyer, Cruiser, Carrier, etc. Can be anything, up to 50 characters long.
***
* HomePort

The port that the ship calls home, and would return to for supplies, repairs or reconditioning. Can be anything, up to 50 characters long.
***
* CommissionDate

**Required**. The date and time the ship was first commissioned to be built. Should be a standard date and time format (e.g. 9/14/1985 12:00:00 AM).
***
* DecommissionDate

The date and time the ship left active service, either by destruction or retirement. Should be a standard date and time format (e.g. 7/5/2016 3:15:40 PM).
***
* HullConfiguration

A value that describes the generation of the ship, as new versions are designed and built. Can be anything, up to 50 characters long.
***
* HullStatus

A description of the hull of the ship. Usual values are "Intact" or "Breached". Can be anything, up to 50 characters long.
***
* DeploymentStatus

The current operational status of the ship. This value determines if the ship is active (returned by a GET request), and must be one of the following values to be considered active:
+ Completed
+ Christened
+ Deployed
+ OnManeuvers
+ InAction
+ DryDock

Other values include:

+ Planned
+ Sunk
+ Decommissioned
***
* CrewComplement

**Required**. An integer that indicates how many sailors can be housed on the ship.
***
* CurrentLongitude

**Required**. A decimal number that indicates the ship's current longitude.

***
* CurrentLatitude

**Required**. A decimal number that indicates the ship's current latitude.

***
* CurrentHeading

**Required**. A decimal number that indicates the ship's current heading (in degrees).

***
* CurrentSpeed

**Required**. A decimal number that indicates the ship's current speed (in knots).

***
* CurrentDepth

**Required**. A decimal number that indicates the ship's current depth (in feet). Typically this will be 0, but may be utilized if the ship is a submarine (or sunk).
***
* CurrentOrders

The current orders of the ship. Can be anything, up to 50 characters long.