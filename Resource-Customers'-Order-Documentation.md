# CUSTOMER ORDER INDEX

######  Route : 
> (base_url)/me/{user_id}/orders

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
	array:2 [▼
	  0 => array:16 [▶]
	  1 => array:16 [▼
	    "bills" => "0"
	    "id" => "9"
	    "user_id" => "4"
	    "supplier_id" => "0"
	    "voucher_id" => "0"
	    "ref_number" => "s15120141"
	    "type" => "sell"
	    "transact_at" => "2015-12-04 15:51:01"
	    "unique_number" => "1"
	    "shipping_cost" => "50000"
	    "voucher_discount" => "0"
	    "created_at" => "2015-12-04 08:49:47"
	    "updated_at" => "2015-12-04 08:51:01"
	    "deleted_at" => null
	    "amount" => "348999"
	    "status" => "delivered"
	  ]
	]

# CUSTOMER ORDER DETAIL

######  Route : 
> (base_url)/me/{user_id}/order/{order_id}

######  Description : 
1. Method  => GET
2. Parameter => (check below)
3. Searchable => (check below)
4. Response => status, data(check below), message(if any).

######  Parameter Data : 
> {
    "access_token": "qx2rjNA4Fm6O4yFDIrQaakO3DkLoDx8jQ71Aznad"
}

######  Response Data : 
	array:19 [▼
	  "bills" => "0"
	  "id" => "4"
	  "user_id" => "4"
	  "supplier_id" => "0"
	  "voucher_id" => "4"
	  "ref_number" => "s15120047"
	  "type" => "sell"
	  "transact_at" => "2015-12-04 15:07:39"
	  "unique_number" => "1"
	  "shipping_cost" => "50000"
	  "voucher_discount" => "50000"
	  "created_at" => "2015-12-04 07:43:29"
	  "updated_at" => "2015-12-04 08:07:39"
	  "deleted_at" => null
	  "amount" => "298999"
	  "status" => "delivered"
	  "orderlogs" => array:4 [▼
	    0 => array:8 [▼
	      "id" => "5"
	      "transaction_id" => "4"
	      "status" => "wait"
	      "changed_at" => "2015-12-04 15:07:39"
	      "created_at" => "2015-12-04 08:07:39"
	      "updated_at" => "2015-12-04 08:07:39"
	      "deleted_at" => null
	      "notes" => ""
	    ]
	    1 => array:8 [▶]
	    2 => array:8 [▶]
	    3 => array:8 [▶]
	  ]
	  "transactiondetails" => array:1 [▼
	    0 => array:10 [▼
	      "id" => "4"
	      "transaction_id" => "4"
	      "varian_id" => "1"
	      "quantity" => "1"
	      "price" => "299000"
	      "discount" => "0"
	      "created_at" => "2015-12-04 07:43:29"
	      "updated_at" => "2015-12-04 07:43:29"
	      "deleted_at" => null
	      "varian" => array:13 [▼
	        "id" => "1"
	        "product_id" => "1"
	        "sku" => "15643208"
	        "size" => "15"
	        "created_at" => "2015-12-03 19:50:11"
	        "updated_at" => "2015-12-30 05:29:12"
	        "deleted_at" => null
	        "current_stock" => "0"
	        "on_hold_stock" => "6"
	        "inventory_stock" => "6"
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
	          "on_hold_stock" => "7"
	          "inventory_stock" => "29"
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
	  ]
	  "shipment" => array:10 [▼
	    "id" => "1"
	    "courier_id" => "2"
	    "transaction_id" => "4"
	    "address_id" => "7"
	    "receipt_number" => "CD127983645"
	    "receiver_name" => "Chelsy Mooy"
	    "created_at" => "2015-12-04 08:07:39"
	    "updated_at" => "2015-12-04 08:14:03"
	    "deleted_at" => null
	    "address" => array:9 [▼
	      "id" => "7"
	      "owner_id" => "0"
	      "owner_type" => ""
	      "phone" => "089654562911"
	      "address" => "Puri Cempaka Putih 2 AS 86"
	      "zipcode" => "65135"
	      "created_at" => "2015-12-04 08:07:39"
	      "updated_at" => "2015-12-04 08:07:39"
	      "deleted_at" => null
	    ]
	  ]
	]

# CUSTOMER CART DETAIL

######  Route : 
> (base_url)/me/{user_id}/incart

######  Description : 
1. Method  => GET
2. Parameter => (check below)
3. Searchable => (check below)
4. Response => status, data(check below), message(if any).

######  Parameter Data : 
> {
    "access_token": "qx2rjNA4Fm6O4yFDIrQaakO3DkLoDx8jQ71Aznad"
}

######  Response Data : 
	array:17 [▼
	  "bills" => "298999"
	  "id" => "5"
	  "user_id" => "1"
	  "supplier_id" => "0"
	  "voucher_id" => "0"
	  "ref_number" => "s15120094"
	  "type" => "sell"
	  "transact_at" => "2015-12-04 15:35:44"
	  "unique_number" => "1"
	  "shipping_cost" => "0"
	  "voucher_discount" => "0"
	  "created_at" => "2015-12-04 08:35:44"
	  "updated_at" => "2015-12-04 08:35:44"
	  "deleted_at" => null
	  "amount" => "298999"
	  "status" => "cart"
	  "transactiondetails" => array:1 [▼
	    0 => array:10 [▼
	      "id" => "5"
	      "transaction_id" => "5"
	      "varian_id" => "1"
	      "quantity" => "1"
	      "price" => "299000"
	      "discount" => "0"
	      "created_at" => "2015-12-04 08:35:44"
	      "updated_at" => "2015-12-04 08:35:44"
	      "deleted_at" => null
	      "varian" => array:13 [▼
	        "id" => "1"
	        "product_id" => "1"
	        "sku" => "15643208"
	        "size" => "15"
	        "created_at" => "2015-12-03 19:50:11"
	        "updated_at" => "2015-12-30 05:29:12"
	        "deleted_at" => null
	        "current_stock" => "0"
	        "on_hold_stock" => "6"
	        "inventory_stock" => "6"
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
	          "on_hold_stock" => "7"
	          "inventory_stock" => "29"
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
	  ]
	]

# CUSTOMER ORDER STORE

######  Route : 
> (base_url)/me/{user_id}/order/store

######  Description : 
1. Method  => POST
2. Parameter => (check below)
3. Searchable => (check below)
4. Response => status, data(check below), message(if any).

######  Parameter Data : 
> {
    "access_token": "qx2rjNA4Fm6O4yFDIrQaakO3DkLoDx8jQ71Aznad"
}

	array:19 [▼
	  "bills" => "0"
	  "id" => "4"
	  "user_id" => "4"
	  "supplier_id" => "0"
	  "voucher_id" => "4"
	  "ref_number" => "s15120047"
	  "type" => "sell"
	  "transact_at" => "2015-12-04 15:07:39"
	  "unique_number" => "1"
	  "shipping_cost" => "50000"
	  "voucher_discount" => "50000"
	  "created_at" => "2015-12-04 07:43:29"
	  "updated_at" => "2015-12-04 08:07:39"
	  "deleted_at" => null
	  "amount" => "298999"
	  "status" => "delivered"
	  "orderlogs" => array:4 [▼
	    0 => array:8 [▼
	      "id" => "5"
	      "transaction_id" => "4"
	      "status" => "wait"
	      "changed_at" => "2015-12-04 15:07:39"
	      "created_at" => "2015-12-04 08:07:39"
	      "updated_at" => "2015-12-04 08:07:39"
	      "deleted_at" => null
	      "notes" => ""
	    ]
	    1 => array:8 [▶]
	    2 => array:8 [▶]
	    3 => array:8 [▶]
	  ]
	  "transactiondetails" => array:1 [▼
	    0 => array:10 [▼
	      "id" => "4"
	      "transaction_id" => "4"
	      "varian_id" => "1"
	      "quantity" => "1"
	      "price" => "299000"
	      "discount" => "0"
	      "created_at" => "2015-12-04 07:43:29"
	      "updated_at" => "2015-12-04 07:43:29"
	      "deleted_at" => null
	      "varian" => array:13 [▼
	        "id" => "1"
	        "product_id" => "1"
	        "sku" => "15643208"
	        "size" => "15"
	        "created_at" => "2015-12-03 19:50:11"
	        "updated_at" => "2015-12-30 05:29:12"
	        "deleted_at" => null
	        "current_stock" => "0"
	        "on_hold_stock" => "6"
	        "inventory_stock" => "6"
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
	          "on_hold_stock" => "7"
	          "inventory_stock" => "29"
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
	  ]
	  "shipment" => array:10 [▼
	    "id" => "1"
	    "courier_id" => "2"
	    "transaction_id" => "4"
	    "address_id" => "7"
	    "receipt_number" => "CD127983645"
	    "receiver_name" => "Chelsy Mooy"
	    "created_at" => "2015-12-04 08:07:39"
	    "updated_at" => "2015-12-04 08:14:03"
	    "deleted_at" => null
	    "address" => array:9 [▼
	      "id" => "7"
	      "owner_id" => "0"
	      "owner_type" => ""
	      "phone" => "089654562911"
	      "address" => "Puri Cempaka Putih 2 AS 86"
	      "zipcode" => "65135"
	      "created_at" => "2015-12-04 08:07:39"
	      "updated_at" => "2015-12-04 08:07:39"
	      "deleted_at" => null
	    ]
	  ]
	]
