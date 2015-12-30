# STOCK CARD

######  Route : 
> (base_url)/product/stock/card/{id}

######  Description : 
1. Method  => GET
2. Parameter => access_token, id
3. Response => status, data(check below), message(if any).

######  Response Data : 
	array:2 [▼
	  0 => array:5 [▼
	    "varian_id" => "2"
	    "transact_at" => "2015-12-04 02:57:13"
	    "stock_in" => "23"
	    "stock_out" => "0"
	    "varian" => array:13 [▼
	      "id" => "2"
	      "product_id" => "1"
	      "sku" => "16254809"
	      "size" => "15.5"
	      "created_at" => "2015-12-03 19:50:30"
	      "updated_at" => "2015-12-30 05:29:12"
	      "deleted_at" => null
	      "current_stock" => "22"
	      "on_hold_stock" => "1"
	      "inventory_stock" => "23"
	      "reserved_stock" => "0"
	      "packed_stock" => "0"
	      "product" => array:20 [▼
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
	    ]
	  ]
	  1 => array:5 [▶]
	]

# CRITICAL STOCK

######  Route : 
> (base_url)/products/stock/critical

######  Description : 
1. Method  => GET
2. Parameter => access_token
3. Response => status, data(check below), message(if any).

######  Response Data : 
	array:2 [▼
	0 => array:13 [▼
	  "id" => "5"
	  "product_id" => "2"
	  "sku" => "13467902"
	  "size" => "15.5"
	  "created_at" => "2015-12-04 08:38:34"
	  "updated_at" => "2015-12-04 08:38:34"
	  "deleted_at" => null
	  "current_stock" => "26"
	  "on_hold_stock" => "0"
	  "inventory_stock" => "26"
	  "reserved_stock" => "0"
	  "packed_stock" => "0"
	  "product" => array:20 [▼
	    "id" => "2"
	    "name" => "Hem Batik Avani"
	    "upc" => "2561348"
	    "slug" => "hem-batik-avani"
	    "description" => "{"description":"<p>Hem lengan pendek dengan motif Avani<\/p>","fit":"<p>"
	    "created_at" => "2015-12-04 08:36:23"
	    "updated_at" => "2015-12-04 08:36:23"
	    "deleted_at" => null
	    "current_stock" => "118"
	    "on_hold_stock" => "1"
	    "inventory_stock" => "121"
	    "reserved_stock" => "2"
	    "packed_stock" => "0"
	    "price" => null
	    "promo_price" => null
	    "thumbnail" => null
	    "image_xs" => null
	    "image_sm" => null
	    "image_md" => null
	    "image_lg" => null
	  ]
	]
	1 => array:13 [▶]
	]


# GLOBAL STOCK / OPNAME

######  Route : 
> (base_url)/products/stock/opname

######  Description : 
1. Method  => GET
2. Parameter => access_token
3. Response => status, data(check below), message(if any).

######  Response Data : 
	array:4 [▼
	  0 => array:13 [▼
	    "id" => "2"
	    "product_id" => "1"
	    "sku" => "16254809"
	    "size" => "15.5"
	    "created_at" => "2015-12-03 19:50:30"
	    "updated_at" => "2015-12-30 05:29:12"
	    "deleted_at" => null
	    "current_stock" => "22"
	    "on_hold_stock" => "1"
	    "inventory_stock" => "23"
	    "reserved_stock" => "0"
	    "packed_stock" => "0"
	    "product" => array:20 [▼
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
	  ]
	  1 => array:13 [▶]
	  2 => array:13 [▶]
	  3 => array:13 [▶]
	]
