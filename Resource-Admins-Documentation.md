# ADMIN INDEX

######  Route : 
> (base_url)/admins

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
	array:3 [▼
	  0 => array:22 [▶]
	  1 => array:22 [▶]
	  2 => array:22 [▼
	    "id" => "3"
	    "name" => "Manager"
	    "email" => "manager@balin.id"
	    "role" => "store_manager"
	    "is_active" => "0"
	    "sso_id" => ""
	    "sso_media" => ""
	    "sso_data" => ""
	    "gender" => "female"
	    "date_of_birth" => "-0001-11-30 00:00:00"
	    "activation_link" => "75ae5eb8a04f02c57ec576ca855aa052"
	    "reset_password_link" => ""
	    "expired_at" => null
	    "last_logged_at" => "2015-12-04 15:23:26"
	    "created_at" => "2015-12-03 18:45:36"
	    "updated_at" => "2015-12-04 08:23:26"
	    "deleted_at" => null
	    "quota_referral" => "11"
	    "reference_name" => "BALIN"
	    "total_point" => "0"
	    "total_reference" => "1"
	    "audits" => array:16 [▼
	      0 => array:11 [▼
	        "id" => "33"
	        "user_id" => "3"
	        "table_id" => "1"
	        "table_type" => "App\Models\Price"
	        "ondate" => "2015-12-04 03:01:45"
	        "event" => "Perubahan harga produk Hem Batik Agni menjadi 50000"
	        "type" => "price_changed"
	        "action" => ""
	        "created_at" => "2015-12-03 20:01:45"
	        "updated_at" => "2015-12-03 20:01:45"
	        "deleted_at" => null
	      ]
	      1 => array:11 [▶]
	      2 => array:11 [▶]
	      3 => array:11 [▶]
	      4 => array:11 [▶]
	      5 => array:11 [▶]
	      6 => array:11 [▶]
	      7 => array:11 [▶]
	      8 => array:11 [▶]
	      9 => array:11 [▶]
	      10 => array:11 [▶]
	      11 => array:11 [▶]
	      12 => array:11 [▶]
	      13 => array:11 [▶]
	      14 => array:11 [▶]
	      15 => array:11 [▶]
	    ]
	  ]
	]


# ADMIN STORE

######  Route : 
> (base_url)/admin/store

######  Description : 
1. Method  => POST
2. Parameter => access_token (check below)
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:22 [▼
	  "id" => "3"
	  "name" => "Manager"
	  "email" => "manager@balin.id"
	  "role" => "store_manager"
	  "is_active" => "0"
	  "sso_id" => ""
	  "sso_media" => ""
	  "sso_data" => ""
	  "gender" => "female"
	  "date_of_birth" => "-0001-11-30 00:00:00"
	  "activation_link" => "75ae5eb8a04f02c57ec576ca855aa052"
	  "reset_password_link" => ""
	  "expired_at" => null
	  "last_logged_at" => "2015-12-04 15:23:26"
	  "created_at" => "2015-12-03 18:45:36"
	  "updated_at" => "2015-12-04 08:23:26"
	  "deleted_at" => null
	  "quota_referral" => "11"
	  "reference_name" => "BALIN"
	  "total_point" => "0"
	  "total_reference" => "1"
	  "audits" => array:16 [▼
	    0 => array:11 [▼
	      "id" => "33"
	      "user_id" => "3"
	      "table_id" => "1"
	      "table_type" => "App\Models\Price"
	      "ondate" => "2015-12-04 03:01:45"
	      "event" => "Perubahan harga produk Hem Batik Agni menjadi 50000"
	      "type" => "price_changed"
	      "action" => ""
	      "created_at" => "2015-12-03 20:01:45"
	      "updated_at" => "2015-12-03 20:01:45"
	      "deleted_at" => null
	    ]
	    1 => array:11 [▶]
	    2 => array:11 [▶]
	    3 => array:11 [▶]
	    4 => array:11 [▶]
	    5 => array:11 [▶]
	    6 => array:11 [▶]
	    7 => array:11 [▶]
	    8 => array:11 [▶]
	    9 => array:11 [▶]
	    10 => array:11 [▶]
	    11 => array:11 [▶]
	    12 => array:11 [▶]
	    13 => array:11 [▶]
	    14 => array:11 [▶]
	    15 => array:11 [▶]
	  ]
	]


# ADMIN DETAIL

######  Route : 
> (base_url)/admin/{id}

######  Description : 
1. Method  => GET
2. Parameter => access_token (check below)
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:22 [▼
	  "id" => "3"
	  "name" => "Manager"
	  "email" => "manager@balin.id"
	  "role" => "store_manager"
	  "is_active" => "0"
	  "sso_id" => ""
	  "sso_media" => ""
	  "sso_data" => ""
	  "gender" => "female"
	  "date_of_birth" => "-0001-11-30 00:00:00"
	  "activation_link" => "75ae5eb8a04f02c57ec576ca855aa052"
	  "reset_password_link" => ""
	  "expired_at" => null
	  "last_logged_at" => "2015-12-04 15:23:26"
	  "created_at" => "2015-12-03 18:45:36"
	  "updated_at" => "2015-12-04 08:23:26"
	  "deleted_at" => null
	  "quota_referral" => "11"
	  "reference_name" => "BALIN"
	  "total_point" => "0"
	  "total_reference" => "1"
	  "audits" => array:16 [▼
	    0 => array:11 [▼
	      "id" => "33"
	      "user_id" => "3"
	      "table_id" => "1"
	      "table_type" => "App\Models\Price"
	      "ondate" => "2015-12-04 03:01:45"
	      "event" => "Perubahan harga produk Hem Batik Agni menjadi 50000"
	      "type" => "price_changed"
	      "action" => ""
	      "created_at" => "2015-12-03 20:01:45"
	      "updated_at" => "2015-12-03 20:01:45"
	      "deleted_at" => null
	    ]
	    1 => array:11 [▶]
	    2 => array:11 [▶]
	    3 => array:11 [▶]
	    4 => array:11 [▶]
	    5 => array:11 [▶]
	    6 => array:11 [▶]
	    7 => array:11 [▶]
	    8 => array:11 [▶]
	    9 => array:11 [▶]
	    10 => array:11 [▶]
	    11 => array:11 [▶]
	    12 => array:11 [▶]
	    13 => array:11 [▶]
	    14 => array:11 [▶]
	    15 => array:11 [▶]
	  ]
	]