# CUSTOMER PROFILE

######  Detail : 
> (base_url)/me/{user_id}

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
	array:22 [▼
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
	  "myreferrals" => array:1 [▼
	    0 => array:12 [▼
	      "id" => "9"
	      "user_id" => "5"
	      "point_log_id" => "0"
	      "reference_id" => "4"
	      "reference_type" => "App\Models\User"
	      "amount" => "50000"
	      "expired_at" => "2016-03-07 09:50:06"
	      "notes" => "Direferensikan Chelsy Mooy"
	      "created_at" => "2015-12-07 02:50:06"
	      "updated_at" => "2015-12-07 02:50:06"
	      "deleted_at" => null
	      "user" => array:21 [▼
	        "id" => "5"
	        "name" => "Cemcem Cumi"
	        "email" => "chelsymooy1108@mail.com"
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
	        "last_logged_at" => "2015-12-07 09:52:25"
	        "created_at" => "2015-12-07 02:48:36"
	        "updated_at" => "2015-12-07 02:53:52"
	        "deleted_at" => null
	        "quota_referral" => "10"
	        "reference_name" => "Chelsy Mooy"
	        "total_point" => "70000"
	        "total_reference" => "0"
	      ]
	    ]
	  ]
	]

# CUSTOMER POINTS

######  Points : 
> (base_url)/me/{user_id}/points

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
	array:1 [▼
	  0 => array:11 [▼
	    "id" => "13"
	    "user_id" => "6"
	    "point_log_id" => "0"
	    "reference_id" => "8"
	    "reference_type" => "App\Models\Voucher"
	    "amount" => "20000"
	    "expired_at" => "2016-03-07 09:55:36"
	    "notes" => "Referensi promo #balinlove"
	    "created_at" => "2015-12-07 02:55:36"
	    "updated_at" => "2015-12-07 02:55:36"
	    "deleted_at" => null
	  ]
	]


# CUSTOMER UPDATE

######  Route : 
> (base_url)/me/{user_id}/update

######  Description : 
1. Method  => POST
2. Parameter => access_token (check below)
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:22 [▼
	  "id" => "4"
	  "name" => "Chelsy Mooy"
	  "email" => "chelsymooy1108@gmail.com2"
	  "password" => "123"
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
	  "myreferrals" => array:1 [▼
	    0 => array:12 [▼
	      "id" => "9"
	      "user_id" => "5"
	      "point_log_id" => "0"
	      "reference_id" => "4"
	      "reference_type" => "App\Models\User"
	      "amount" => "50000"
	      "expired_at" => "2016-03-07 09:50:06"
	      "notes" => "Direferensikan Chelsy Mooy"
	      "created_at" => "2015-12-07 02:50:06"
	      "updated_at" => "2015-12-07 02:50:06"
	      "deleted_at" => null
	      "user" => array:21 [▼
	        "id" => "5"
	        "name" => "Cemcem Cumi"
	        "email" => "chelsymooy1108@mail.com"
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
	        "last_logged_at" => "2015-12-07 09:52:25"
	        "created_at" => "2015-12-07 02:48:36"
	        "updated_at" => "2015-12-07 02:53:52"
	        "deleted_at" => null
	        "quota_referral" => "10"
	        "reference_name" => "Chelsy Mooy"
	        "total_point" => "70000"
	        "total_reference" => "0"
	      ]
	    ]
	  ]
	]

# CUSTOMER REDEEM CODE

######  Route : 
> (base_url)/me/{user_id}/redeem

######  Description : 
1. Method  => POST
2. Parameter => access_token (check below)
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:1 [▼
	  "code" => "xxx"
	]

# CLUSTER DELETE

######  Route : 
> (base_url)/cluster/delete/{id}

######  Description : 
1. Method  => DELETE
2. Parameter => (check below)
3. Response => status, data(detail), message(if any).
