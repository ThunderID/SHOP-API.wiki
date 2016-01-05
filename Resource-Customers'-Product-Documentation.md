# CUSTOMER RECOMMENDED PRODUCT INDEX

######  Route : 
> (base_url)/me/{user_id}/products/recommended

######  Description : 
1. Method  => GET
2. Parameter => (check below)
3. Searchable => (check below)
4. Response => status, data(check below), message(if any).

######  Parameter Data : 
> {
    "access_token": "qx2rjNA4Fm6O4yFDIrQaakO3DkLoDx8jQ71Aznad",
    "search": {
        "function": "parameter"
    }
}

######  Searchable Data : 
* 

######  Response Data : 
	array:7 [▼
	  0 => array:20 [▼
	    "id" => "1"
	    "name" => "Hem Batik Agni"
	    "upc" => "25640213"
	    "slug" => "hem-batik-agni"
	    "description" => "{"description":"<p>cek<br><\/p>","fit":"<p>cek<br><\/p>"}"
	    "created_at" => "2015-12-03 19:49:38"
	    "updated_at" => "2015-12-30 05:40:12"
	    "deleted_at" => null
	    "current_stock" => "22"
	    "on_hold_stock" => "1"
	    "inventory_stock" => "23"
	    "reserved_stock" => "0"
	    "packed_stock" => "0"
	    "price" => null
	    "promo_price" => null
	    "thumbnail" => null
	    "image_xs" => null
	    "image_sm" => null
	    "image_md" => null
	    "image_lg" => null
	  ]
	  1 => array:20 [▶]
	  2 => array:20 [▶]
	  3 => array:20 [▶]
	  4 => array:20 [▶]
	  5 => array:20 [▶]
	  6 => array:20 [▶]
	]

# CUSTOMER PURCHASED PRODUCT INDEX

######  Route : 
> (base_url)/me/{user_id}/products/purchased

######  Description : 
1. Method  => GET
2. Parameter => (check below)
3. Searchable => (check below)
4. Response => status, data(check below), message(if any).

######  Parameter Data : 
> {
    "access_token": "qx2rjNA4Fm6O4yFDIrQaakO3DkLoDx8jQ71Aznad",
    "search": {
        "function": "parameter"
    }
}


# CUSTOMER VIEWED PRODUCT INDEX

######  Route : 
> (base_url)/me/{user_id}/products/viewed

######  Description : 
1. Method  => GET
2. Parameter => (check below)
3. Searchable => (check below)
4. Response => status, data(check below), message(if any).

######  Parameter Data : 
> {
    "access_token": "qx2rjNA4Fm6O4yFDIrQaakO3DkLoDx8jQ71Aznad",
    "search": {
        "function": "parameter"
    }
}
