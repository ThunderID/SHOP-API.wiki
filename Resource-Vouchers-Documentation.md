# VOUCHER INDEX

######  Route : 
> (base_url)/vouchers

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
	array:3 [▼
	  0 => array:12 [▼
	    "id" => "4"
	    "user_id" => null
	    "code" => "flick02654"
	    "type" => "free_shipping_cost"
	    "value" => "0"
	    "started_at" => "2015-12-04 12:00:00"
	    "expired_at" => "2015-12-05 17:00:00"
	    "created_at" => "2015-12-04 07:38:06"
	    "updated_at" => "2015-12-04 07:38:06"
	    "deleted_at" => null
	    "quota" => "0"
	    "quotalogs" => array:6 [▼
	      0 => array:7 [▼
	        "id" => "4"
	        "voucher_id" => "4"
	        "amount" => "5"
	        "notes" => ""
	        "created_at" => "2015-12-04 07:38:23"
	        "updated_at" => "2015-12-04 07:38:23"
	        "deleted_at" => null
	      ]
	      1 => array:7 [▶]
	      2 => array:7 [▶]
	      3 => array:7 [▶]
	      4 => array:7 [▶]
	      5 => array:7 [▶]
	    ]
	  ]
	  1 => array:12 [▶]
	  2 => array:12 [▶]
	]

# VOUCHER STORE

######  Route : 
> (base_url)/voucher/store

######  Description : 
1. Method  => POST
2. Parameter => access_token (check below)
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:13 [▼
	    "id" => "4"
	    "user_id" => null
	    "code" => "flick02654"
	    "type" => "free_shipping_cost"
	    "value" => "0"
	    "started_at" => "2015-12-04 12:00:00"
	    "expired_at" => "2015-12-05 17:00:00"
	    "created_at" => "2015-12-04 07:38:06"
	    "updated_at" => "2015-12-04 07:38:06"
	    "deleted_at" => null
	    "quota" => "0"
	    "quotalogs" => array:6 [▼
	      0 => array:7 [▼
	        "id" => "4"
	        "voucher_id" => "4"
	        "amount" => "5"
	        "notes" => ""
	        "created_at" => "2015-12-04 07:38:23"
	        "updated_at" => "2015-12-04 07:38:23"
	        "deleted_at" => null
	      ]
	      1 => array:7 [▶]
	      2 => array:7 [▶]
	      3 => array:7 [▶]
	      4 => array:7 [▶]
	      5 => array:7 [▶]
	]

# VOUCHER DETAIL

######  Route : 
> (base_url)/voucher/{id}

######  Description : 
1. Method  => GET
2. Parameter => access_token (check below)
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:13 [▼
	    "id" => "4"
	    "user_id" => null
	    "code" => "flick02654"
	    "type" => "free_shipping_cost"
	    "value" => "0"
	    "started_at" => "2015-12-04 12:00:00"
	    "expired_at" => "2015-12-05 17:00:00"
	    "created_at" => "2015-12-04 07:38:06"
	    "updated_at" => "2015-12-04 07:38:06"
	    "deleted_at" => null
	    "quota" => "0"
	    "quotalogs" => array:6 [▼
	      0 => array:7 [▼
	        "id" => "4"
	        "voucher_id" => "4"
	        "amount" => "5"
	        "notes" => ""
	        "created_at" => "2015-12-04 07:38:23"
	        "updated_at" => "2015-12-04 07:38:23"
	        "deleted_at" => null
	      ]
	      1 => array:7 [▶]
	      2 => array:7 [▶]
	      3 => array:7 [▶]
	      4 => array:7 [▶]
	      5 => array:7 [▶]
	    ]
	    "sales" => array:2 [▼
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
	        "customer" => array:21 [▼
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
	    ]
	]

# VOUCHER DELETE

######  Route : 
> (base_url)/voucher/delete/{id}

######  Description : 
1. Method  => DELETE
2. Parameter => (check below)
3. Response => status, data(detail), message(if any).
