# PURCHASE INDEX

######  Route : 
> (base_url)/purchases

######  Description : 
1. Method  => GET
2. Parameter => (check below)
3. Searchable => (check below)
4. Response => status, data(check below), message(if any).

######  Parameter Data : 
> {
    "access_token": "qx2rjNA4Fm6O4yFDIrQaakO3DkLoDx8jQ71Aznad",
    "search": {
        "searchscope": "parameter"
    }
}

######  Searchable Data : 
* 

######  Response Data : 
	array:9 [▼
	  0 => array:18 [▼
	    "id" => "1"
	    "user_id" => "0"
	    "supplier_id" => "2"
	    "voucher_id" => "0"
	    "ref_number" => "b1512040001"
	    "type" => "buy"
	    "transact_at" => "2015-12-04 02:53:27"
	    "unique_number" => "0"
	    "shipping_cost" => "0"
	    "voucher_discount" => "0"
	    "created_at" => "2015-12-03 19:53:27"
	    "updated_at" => "2015-12-03 19:53:27"
	    "deleted_at" => null
	    "amount" => "1743000"
	    "status" => "delivered"
	    "transactionlogs" => array:1 [▼
	      0 => array:8 [▼
	        "id" => "1"
	        "transaction_id" => "1"
	        "status" => "delivered"
	        "changed_at" => "2015-12-04 02:53:27"
	        "created_at" => "2015-12-03 19:53:27"
	        "updated_at" => "2015-12-03 19:53:27"
	        "deleted_at" => null
	        "notes" => ""
	      ]
	    ]
	    "supplier" => array:5 [▼
	      "id" => "2"
	      "name" => "Balin Tailor"
	      "created_at" => "2015-12-03 19:52:22"
	      "updated_at" => "2015-12-03 19:52:22"
	      "deleted_at" => null
	    ]
	    "transactiondetails" => array:1 [▼
	      0 => array:10 [▼
	        "id" => "1"
	        "transaction_id" => "1"
	        "varian_id" => "1"
	        "quantity" => "7"
	        "price" => "249000"
	        "discount" => "0"
	        "created_at" => "2015-12-03 19:53:27"
	        "updated_at" => "2015-12-03 19:53:27"
	        "deleted_at" => null
	        "varian" => null
	      ]
	    ]
	  ]
	  1 => array:18 [▶]
	  2 => array:18 [▶]
	  3 => array:18 [▶]
	  4 => array:18 [▶]
	  5 => array:18 [▶]
	  6 => array:18 [▶]
	  7 => array:18 [▶]
	  8 => array:18 [▶]
	]



# PURCHASE STORE

######  Route : 
> (base_url)/purchase/store

######  Description : 
1. Method  => POST
2. Parameter => access_token (check below)
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:18 [▼
	  "id" => "1"
	  "user_id" => "0"
	  "supplier_id" => "2"
	  "voucher_id" => "0"
	  "ref_number" => "b1512040001"
	  "type" => "buy"
	  "transact_at" => "2015-12-04 02:53:27"
	  "unique_number" => "0"
	  "shipping_cost" => "0"
	  "voucher_discount" => "0"
	  "created_at" => "2015-12-03 19:53:27"
	  "updated_at" => "2015-12-03 19:53:27"
	  "deleted_at" => null
	  "amount" => "1743000"
	  "status" => "delivered"
	  "transactionlogs" => array:1 [▼
	    0 => array:8 [▼
	      "id" => "1"
	      "transaction_id" => "1"
	      "status" => "delivered"
	      "changed_at" => "2015-12-04 02:53:27"
	      "created_at" => "2015-12-03 19:53:27"
	      "updated_at" => "2015-12-03 19:53:27"
	      "deleted_at" => null
	      "notes" => ""
	    ]
	  ]
	  "supplier" => array:5 [▼
	    "id" => "2"
	    "name" => "Balin Tailor"
	    "created_at" => "2015-12-03 19:52:22"
	    "updated_at" => "2015-12-03 19:52:22"
	    "deleted_at" => null
	  ]
	  "transactiondetails" => array:1 [▼
	    0 => array:10 [▼
	      "id" => "1"
	      "transaction_id" => "1"
	      "varian_id" => "1"
	      "quantity" => "7"
	      "price" => "249000"
	      "discount" => "0"
	      "created_at" => "2015-12-03 19:53:27"
	      "updated_at" => "2015-12-03 19:53:27"
	      "deleted_at" => null
	      "varian" => null
	    ]
	  ]
	]


# PURCHASE DETAIL

######  Route : 
> (base_url)/purchase/{id}

######  Description : 
1. Method  => GET
2. Parameter => access_token (check below)
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:18 [▼
	  "id" => "1"
	  "user_id" => "0"
	  "supplier_id" => "2"
	  "voucher_id" => "0"
	  "ref_number" => "b1512040001"
	  "type" => "buy"
	  "transact_at" => "2015-12-04 02:53:27"
	  "unique_number" => "0"
	  "shipping_cost" => "0"
	  "voucher_discount" => "0"
	  "created_at" => "2015-12-03 19:53:27"
	  "updated_at" => "2015-12-03 19:53:27"
	  "deleted_at" => null
	  "amount" => "1743000"
	  "status" => "delivered"
	  "transactionlogs" => array:1 [▼
	    0 => array:8 [▼
	      "id" => "1"
	      "transaction_id" => "1"
	      "status" => "delivered"
	      "changed_at" => "2015-12-04 02:53:27"
	      "created_at" => "2015-12-03 19:53:27"
	      "updated_at" => "2015-12-03 19:53:27"
	      "deleted_at" => null
	      "notes" => ""
	    ]
	  ]
	  "supplier" => array:5 [▼
	    "id" => "2"
	    "name" => "Balin Tailor"
	    "created_at" => "2015-12-03 19:52:22"
	    "updated_at" => "2015-12-03 19:52:22"
	    "deleted_at" => null
	  ]
	  "transactiondetails" => array:1 [▼
	    0 => array:10 [▼
	      "id" => "1"
	      "transaction_id" => "1"
	      "varian_id" => "1"
	      "quantity" => "7"
	      "price" => "249000"
	      "discount" => "0"
	      "created_at" => "2015-12-03 19:53:27"
	      "updated_at" => "2015-12-03 19:53:27"
	      "deleted_at" => null
	      "varian" => null
	    ]
	  ]
	]


# PURCHASE DELETE

######  Route : 
> (base_url)/purchase/delete/{id}

######  Description : 
1. Method  => DELETE
2. Parameter => (check below)
3. Response => status, data(detail), message(if any).
