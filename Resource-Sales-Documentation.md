# PURCHASE INDEX

######  Route : 
> (base_url)/sales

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
	array:22 [▼
	  0 => array:16 [▼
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
	    "amount" => "238999"
	    "status" => "delivered"
	    "user" => array:21 [▼
	      "id" => "4"
	      "name" => "Chelsy Mooy"
	      "email" => "chelsymooy1108@gmail.com2"
	      "role" => "customer"
	      "is_active" => "1"
	      "sso_id" => ""
	      "sso_media" => ""
	      "sso_data" => ""
	      "gender" => "female"
	      "date_of_birth" => "1993-08-11 00:00:00"
	      "activation_link" => ""
	      "reset_password_link" => ""
	      "expired_at" => null
	      "last_logged_at" => "2015-12-04 15:11:02"
	      "created_at" => "2015-12-04 07:42:08"
	      "updated_at" => "2015-12-04 08:11:02"
	      "deleted_at" => null
	      "quota_referral" => "9"
	      "reference_name" => "Manager"
	      "total_point" => "10000"
	      "total_reference" => "1"
	    ]
	  ]
	  1 => array:16 [▶]
	  2 => array:16 [▶]
	  3 => array:16 [▶]
	  4 => array:16 [▶]
	  5 => array:16 [▶]
	  6 => array:16 [▶]
	  7 => array:16 [▶]
	  8 => array:16 [▶]
	  9 => array:16 [▶]
	  10 => array:16 [▶]
	  11 => array:16 [▶]
	  12 => array:16 [▶]
	  13 => array:16 [▶]
	  14 => array:16 [▶]
	  15 => array:16 [▶]
	  16 => array:16 [▶]
	  17 => array:16 [▶]
	  18 => array:16 [▶]
	  19 => array:16 [▶]
	  20 => array:16 [▶]
	  21 => array:16 [▶]
	]

# SALE UPDATE STATUS

######  Route : 
> (base_url)/sale/update/status

######  Description : 
1. Method  => POST
2. Parameter => access_token (check below)
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:18 [▼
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
	  "amount" => "238999"
	  **"status" => "delivered"**
	  "transactionlogs" => array:5 [▶]
	  "user" => array:21 [▶]
	  "transactiondetails" => array:1 [▶]
	]

# SALE DETAIL

######  Route : 
> (base_url)/sale/{id}

######  Description : 
1. Method  => GET
2. Parameter => access_token (check below)
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:18 [▼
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
	  "amount" => "238999"
	  "status" => "delivered"
	  "transactionlogs" => array:5 [▼
	    0 => array:8 [▼
	      "id" => "4"
	      "transaction_id" => "4"
	      "status" => "cart"
	      "changed_at" => "2015-12-04 14:43:29"
	      "created_at" => "2015-12-04 07:43:29"
	      "updated_at" => "2015-12-04 07:43:29"
	      "deleted_at" => null
	      "notes" => ""
	    ]
	    1 => array:8 [▶]
	    2 => array:8 [▶]
	    3 => array:8 [▶]
	    4 => array:8 [▶]
	  ]
	  "user" => array:21 [▼
	    "id" => "4"
	    "name" => "Chelsy Mooy"
	    "email" => "chelsymooy1108@gmail.com2"
	    "role" => "customer"
	    "is_active" => "1"
	    "sso_id" => ""
	    "sso_media" => ""
	    "sso_data" => ""
	    "gender" => "female"
	    "date_of_birth" => "1993-08-11 00:00:00"
	    "activation_link" => ""
	    "reset_password_link" => ""
	    "expired_at" => null
	    "last_logged_at" => "2015-12-04 15:11:02"
	    "created_at" => "2015-12-04 07:42:08"
	    "updated_at" => "2015-12-04 08:11:02"
	    "deleted_at" => null
	    "quota_referral" => "9"
	    "reference_name" => "Manager"
	    "total_point" => "10000"
	    "total_reference" => "1"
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
	      "varian" => null
	    ]
	  ]
	]
