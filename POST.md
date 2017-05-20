A POST request to /api/VesselsApi/ requires a JSON array object representing a new ship to be the body of the request. The ship object should be an array of objects, each with a "name" and "value" property. 

An example array is below:

`
    [
           {
		"name": "Name",
		"value": "Enterprise"
	}, {
		"name": "VesselClass",
		"value": "Carrier"
	}, {
		"name": "HomePort",
		"value": "New York"
	}, {
		"name": "CommissionDate",
		"value": "9/14/1985 12:00:00 AM"
	}, {
		"name": "DecommissionDate",
		"value": ""
	}, {
		"name": "HullConfiguration",
		"value": "Version 3.2"
	}, {
		"name": "HullStatus",
		"value": "Intact"
	}, {
		"name": "DeploymentStatus",
		"value": "Deployed"
	}, {
		"name": "CrewComplement",
		"value": "432"
	}, {
		"name": "CurrentLongitude",
		"value": "40.65421"
	}, {
		"name": "CurrentLatitude",
		"value": "-72.21654"
	}, {
		"name": "CurrentHeading",
		"value": "56.615"
	}, {
		"name": "CurrentSpeed",
		"value": "11.5654"
	}, {
		"name": "CurrentDepth",
		"value": "0"
	}, {
		"name": "CurrentOrders",
		"value": "Patrol eastern seaboard"
	}
    ]
`
