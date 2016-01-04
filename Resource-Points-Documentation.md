# POINT INDEX

######  Route : 
> (base_url)/points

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
        "function": "parameter"
    }
}

######  Searchable Data : 
* 

######  Response Data : 
	array:51 [▼
	  0 => array:12 [▼
	    "id" => "1"
	    "user_id" => "4"
	    "point_log_id" => "0"
	    "reference_id" => "0"
	    "reference_type" => ""
	    "amount" => "10000"
	    "expired_at" => "2016-03-04 14:42:30"
	    "notes" => "Welcome Gift dari BALIN"
	    "created_at" => "2015-12-04 07:42:30"
	    "updated_at" => "2015-12-04 07:42:30"
	    "deleted_at" => null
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
	  1 => array:12 [▶]
	  2 => array:12 [▶]
	  3 => array:12 [▶]
	]


# CLUSTER STORE

######  Route : 
> (base_url)/point/store

######  Description : 
1. Method  => POST
2. Parameter => access_token (check below), type
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:12 [▼
	  "id" => "1"
	  "user_id" => "4"
	  "point_log_id" => "0"
	  "reference_id" => "0"
	  "reference_type" => ""
	  "amount" => "10000"
	  "expired_at" => "2016-03-04 14:42:30"
	  "notes" => "Welcome Gift dari BALIN"
	  "created_at" => "2015-12-04 07:42:30"
	  "updated_at" => "2015-12-04 07:42:30"
	  "deleted_at" => null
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