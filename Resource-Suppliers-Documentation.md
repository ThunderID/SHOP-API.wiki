# SUPPLIER INDEX

######  Route : 
> (base_url)/suppliers

######  Description : 
1. Method  => GET
2. Parameter => (check below)
3. Searchable => (check below)
4. Response => status, data(check below), message(if any).

######  Parameter Data : 
> {
    "access_token": "qx2rjNA4Fm6O4yFDIrQaakO3DkLoDx8jQ71Aznad",
    "search": {
        "name": "batiq"
    }
}

######  Searchable Data : 
* name

######  Response Data : 
	array:2 [▼
	  0 => array:5 [▼
	    "id" => "1"
	    "name" => "BatiQ"
	    "created_at" => "2015-12-03 18:57:13"
	    "updated_at" => "2015-12-03 18:57:13"
	    "deleted_at" => null
	  ]
	  1 => array:5 [▶]
	]


# SUPPLIER STORE

######  Route : 
> (base_url)/supplier/store

######  Description : 
1. Method  => POST
2. Parameter => access_token (check below)
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:5 [▼
	  "id" => "1"
	  "name" => "BatiQ"
	  "created_at" => "2015-12-03 18:57:13"
	  "updated_at" => "2015-12-03 18:57:13"
	  "deleted_at" => null
	]

# SUPPLIER DETAIL

######  Route : 
> (base_url)/supploer/{id}

######  Description : 
1. Method  => GET
2. Parameter => access_token (check below), id
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:5 [▼
	  "id" => "1"
	  "name" => "BatiQ"
	  "created_at" => "2015-12-03 18:57:13"
	  "updated_at" => "2015-12-03 18:57:13"
	  "deleted_at" => null
	]


# SUPPLIER DELETE

######  Route : 
> (base_url)/supplier/delete/{id}

######  Description : 
1. Method  => DELETE
2. Parameter => (check below)
3. Response => status, data(detail), message(if any).
