# SALE INDEX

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
	  0 => array:17 [▼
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
	  1 => array:17 [▶]
	  2 => array:17 [▶]
	  3 => array:17 [▶]
	  4 => array:17 [▶]
	  5 => array:17 [▶]
	  6 => array:17 [▶]
	  7 => array:17 [▶]
	  8 => array:17 [▶]
	  9 => array:17 [▶]
	  10 => array:17 [▶]
	  11 => array:17 [▶]
	  12 => array:17 [▶]
	  13 => array:17 [▶]
	  14 => array:17 [▶]
	  15 => array:17 [▶]
	  16 => array:17 [▶]
	  17 => array:17 [▶]
	  18 => array:17 [▶]
	  19 => array:17 [▶]
	  20 => array:17 [▶]
	  21 => array:17 [▶]
	]

# SALE UPDATE STATUS

######  Route : 
> (base_url)/sale/update/status

######  Description : 
1. Method  => POST
2. Parameter => access_token (check below)
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:22 [▼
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
	  "paidpointlogs" => array:2 [▼
	    0 => array:11 [▼
	      "id" => "4"
	      "user_id" => "4"
	      "point_log_id" => "1"
	      "reference_id" => "4"
	      "reference_type" => "App\Models\Transaction"
	      "amount" => "-10000"
	      "expired_at" => "2016-03-04 14:42:30"
	      "notes" => "Pembayaran Belanja #s15120047"
	      "created_at" => "2015-12-04 08:07:39"
	      "updated_at" => "2015-12-04 08:07:39"
	      "deleted_at" => null
	    ]
	    1 => array:11 [▼
	      "id" => "5"
	      "user_id" => "4"
	      "point_log_id" => "2"
	      "reference_id" => "4"
	      "reference_type" => "App\Models\Transaction"
	      "amount" => "-50000"
	      "expired_at" => "2016-03-04 14:43:15"
	      "notes" => "Pembayaran Belanja #s15120047"
	      "created_at" => "2015-12-04 08:07:40"
	      "updated_at" => "2015-12-04 08:07:40"
	      "deleted_at" => null
	    ]
	  ]
	  "payment" => array:11 [▼
	    "id" => "1"
	    "transaction_id" => "4"
	    "method" => "Bank Transfer"
	    "destination" => "BCA"
	    "account_name" => "Chelsy Mooy"
	    "account_number" => "0105252634"
	    "ondate" => "2015-12-04 00:00:00"
	    "amount" => "238999"
	    "created_at" => "2015-12-04 08:13:21"
	    "updated_at" => "2015-12-04 08:13:21"
	    "deleted_at" => null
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

# SALE DETAIL

######  Route : 
> (base_url)/sale/{id}

######  Description : 
1. Method  => GET
2. Parameter => access_token (check below)
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:22 [▼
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
	  "paidpointlogs" => array:2 [▼
	    0 => array:11 [▼
	      "id" => "4"
	      "user_id" => "4"
	      "point_log_id" => "1"
	      "reference_id" => "4"
	      "reference_type" => "App\Models\Transaction"
	      "amount" => "-10000"
	      "expired_at" => "2016-03-04 14:42:30"
	      "notes" => "Pembayaran Belanja #s15120047"
	      "created_at" => "2015-12-04 08:07:39"
	      "updated_at" => "2015-12-04 08:07:39"
	      "deleted_at" => null
	    ]
	    1 => array:11 [▼
	      "id" => "5"
	      "user_id" => "4"
	      "point_log_id" => "2"
	      "reference_id" => "4"
	      "reference_type" => "App\Models\Transaction"
	      "amount" => "-50000"
	      "expired_at" => "2016-03-04 14:43:15"
	      "notes" => "Pembayaran Belanja #s15120047"
	      "created_at" => "2015-12-04 08:07:40"
	      "updated_at" => "2015-12-04 08:07:40"
	      "deleted_at" => null
	    ]
	  ]
	  "payment" => array:11 [▼
	    "id" => "1"
	    "transaction_id" => "4"
	    "method" => "Bank Transfer"
	    "destination" => "BCA"
	    "account_name" => "Chelsy Mooy"
	    "account_number" => "0105252634"
	    "ondate" => "2015-12-04 00:00:00"
	    "amount" => "238999"
	    "created_at" => "2015-12-04 08:13:21"
	    "updated_at" => "2015-12-04 08:13:21"
	    "deleted_at" => null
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

