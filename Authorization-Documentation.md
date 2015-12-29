######  Route : 
> (base_url)/oauth/access_token

######  Description : 
1. Method  => POST
2. Parameter => username, password, grant_type, client_id, client_secret
3. Response => status, data(check below), message(if any).

###### Response : 
> {
    "token": {
        "access_token": "EMHt0Ks8ScjIYz1tvV3FrqPiEWOj9ATAKT0wy1vA",
        "token_type": "Bearer",
        "expires_in": 604800
    },
    "me": {
        "id": "1",
        "name": "BALIN",
        "email": "cs@balin.id",
        "role": "admin",
        "is_active": "0",
        "sso_id": "",
        "sso_media": "",
        "sso_data": "",
        "gender": "male",
        "date_of_birth": "-0001-11-30 00:00:00",
        "activation_link": "4cd3b4a2f1b4d60d53a85fc613fe36ea",
        "reset_password_link": "0292fcea7791552414b2419a4997c7d9",
        "expired_at": "2016-02-04 03:12:29",
        "last_logged_at": "2015-12-07 09:55:15",
        "created_at": "2015-12-03 18:45:25",
        "updated_at": "2015-12-07 02:55:15",
        "deleted_at": null,
        "quota_referral": "22",
        "reference_name": "BALIN",
        "total_point": "20000",
        "total_reference": "2"
    }
}