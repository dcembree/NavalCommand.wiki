A PUT request to /api/VesselsApi/[vessel id] requires the same JSON object array as the POST request, with the addition of the "Id" field. The value of this field must match the [vessel id] in the URL being called.

An example array is provided below:

`
[
        {
		"name": "Id",
		"value": "1"
	}, {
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