# CLUSTER INDEX

######  Route : 
> (base_url)/clusters

######  Description : 
1. Method  => GET
2. Parameter => (check below)
3. Searchable => (check below)
4. Response => status, data(check below), message(if any).

######  Parameter Data : 
> {
    "access_token": "qx2rjNA4Fm6O4yFDIrQaakO3DkLoDx8jQ71Aznad",
    "type": "category",
    "search": {
        "name": "new item"
    }
}

######  Searchable Data : 
* name

######  Response Data : 
	array:9 [▼
	  0 => array:10 [▶]
	  1 => array:10 [▼
	    "id" => "3"
	    "category_id" => "2"
	    "type" => "tag"
	    "path" => "2"
	    "slug" => "lengan-pendek"
	    "name" => "Pendek"
	    "created_at" => "2015-12-03 19:31:47"
	    "updated_at" => "2015-12-07 04:56:52"
	    "deleted_at" => null
	    "tag" => array:9 [▶]
	  ]
	  2 => array:10 [▶]
	  3 => array:10 [▶]
	  4 => array:10 [▶]
	  5 => array:10 [▶]
	  6 => array:10 [▶]
	  7 => array:10 [▶]
	  8 => array:10 [▶]
	]


# CLUSTER STORE

######  Route : 
> (base_url)/cluster/store

######  Description : 
1. Method  => POST
2. Parameter => access_token (check below), type
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:11 [▼
	  "id" => "3"
	  "category_id" => "2"
	  "type" => "tag"
	  "path" => "2"
	  "slug" => "lengan-pendek"
	  "name" => "Pendek"
	  "created_at" => "2015-12-03 19:31:47"
	  "updated_at" => "2015-12-07 04:56:52"
	  "deleted_at" => null
	  "tag" => array:9 [▶]
	  "products" => array:2 [▼
	    0 => array:21 [▼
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
	      "pivot" => array:2 [▶]
	    ]
	    1 => array:21 [▶]
	  ]
	]

# CLUSTER DETAIL

######  Route : 
> (base_url)/cluster/{id}

######  Description : 
1. Method  => GET
2. Parameter => access_token (check below), type
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:11 [▼
	  "id" => "3"
	  "category_id" => "2"
	  "type" => "tag"
	  "path" => "2"
	  "slug" => "lengan-pendek"
	  "name" => "Pendek"
	  "created_at" => "2015-12-03 19:31:47"
	  "updated_at" => "2015-12-07 04:56:52"
	  "deleted_at" => null
	  "tag" => array:9 [▶]
	  "products" => array:2 [▼
	    0 => array:21 [▼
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
	      "pivot" => array:2 [▶]
	    ]
	    1 => array:21 [▶]
	  ]
	]

# CLUSTER DELETE

######  Route : 
> (base_url)/cluster/delete/{id}

######  Description : 
1. Method  => DELETE
2. Parameter => (check below)
3. Response => status, data(detail), message(if any).
