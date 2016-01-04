# COURIER INDEX

######  Route : 
> (base_url)/couriers

######  Description : 
1. Method  => GET
2. Parameter => (check below)
3. Searchable => (check below)
4. Response => status, data(check below), message(if any).

######  Parameter Data : 
> {
    "access_token": "qx2rjNA4Fm6O4yFDIrQaakO3DkLoDx8jQ71Aznad",
    "search": {
        "name": "JNE"
    }
}

######  Searchable Data : 
* name

######  Response Data : 
	array:1 [▼
	  0 => array:6 [▼
	    "id" => "2"
	    "name" => "JNE"
	    "created_at" => "2015-12-04 07:49:00"
	    "updated_at" => "2015-12-04 07:49:00"
	    "deleted_at" => null
	    "shippingcosts" => array:2 [▼
	      0 => array:9 [▼
	        "id" => "1"
	        "courier_id" => "2"
	        "start_postal_code" => "65130"
	        "end_postal_code" => "65135"
	        "cost" => "50000"
	        "started_at" => "2015-12-04 15:24:01"
	        "created_at" => "2015-12-04 08:07:21"
	        "updated_at" => "2015-12-04 08:24:01"
	        "deleted_at" => null
	      ]
	      1 => array:9 [▶]
	    ]
	  ]
	]


# COURIER STORE

######  Route : 
> (base_url)/courier/store

######  Description : 
1. Method  => POST
2. Parameter => ['access_token' => xxx, 'courier' => $array_of_parameter]
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:6 [▼
	  "id" => "2"
	  "name" => "JNE"
	  "created_at" => "2015-12-04 07:49:00"
	  "updated_at" => "2015-12-04 07:49:00"
	  "deleted_at" => null
	  "shippingcosts" => array:2 [▼
	    0 => array:9 [▼
	      "id" => "1"
	      "courier_id" => "2"
	      "start_postal_code" => "65130"
	      "end_postal_code" => "65135"
	      "cost" => "50000"
	      "started_at" => "2015-12-04 15:24:01"
	      "created_at" => "2015-12-04 08:07:21"
	      "updated_at" => "2015-12-04 08:24:01"
	      "deleted_at" => null
	    ]
	    1 => array:9 [▶]
	  ]
	]

# COURIER DETAIL

######  Route : 
> (base_url)/courier/{id}

######  Description : 
1. Method  => GET
2. Parameter => access_token (check below), id
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:6 [▼
	  "id" => "2"
	  "name" => "JNE"
	  "created_at" => "2015-12-04 07:49:00"
	  "updated_at" => "2015-12-04 07:49:00"
	  "deleted_at" => null
	  "shippingcosts" => array:2 [▼
	    0 => array:9 [▼
	      "id" => "1"
	      "courier_id" => "2"
	      "start_postal_code" => "65130"
	      "end_postal_code" => "65135"
	      "cost" => "50000"
	      "started_at" => "2015-12-04 15:24:01"
	      "created_at" => "2015-12-04 08:07:21"
	      "updated_at" => "2015-12-04 08:24:01"
	      "deleted_at" => null
	    ]
	    1 => array:9 [▶]
	  ]
	]

# COURIER DELETE

######  Route : 
> (base_url)/courier/delete/{id}

######  Description : 
1. Method  => DELETE
2. Parameter => (check below)
3. Response => status, data(detail), message(if any).
