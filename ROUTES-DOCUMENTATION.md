Welcome to the SHOP-API Routes Documentation!

# AUTHORIZE

######  Route : 
> (base_url)/oauth/access_token

######  Description : 
1. Method  => POST
2. Parameter => username, password, grant_type, client_id, client_secret
3. Response => status, data(access_token, token_type, expires_in), message(if any).


# RESOURCE

#### Products Index

######  Route : 
> (base_url)/products

######  Description : 
1. Method  => GET
2. Parameter => access_token
3. Response => status, data(check below), message(if any).

######  Response Data : 
>     array:3 [▼
      0 => array:21 [▼
        "id" => "1"
        "name" => "Hem Batik Agni"
        "upc" => "25640213"
        "slug" => "hem-batik-agni"
        "description" => "{"description":"<p>Desc<br><\/p>","fit":"<p>Fit<br><\/p>"}"
        "created_at" => "2015-12-03 19:49:38"
        "updated_at" => "2015-12-22 08:44:18"
        "deleted_at" => null
        "current_stock" => "33"
        "on_hold_stock" => "8"
        "inventory_stock" => "41"
        "reserved_stock" => "0"
        "packed_stock" => "0"
        "price" => "299000"
        "promo_price" => "0"
        "thumbnail" => "http://drive.thunder.id/file/public/4/8/2015/12/04/09/1-a.jpg"
        "image_xs" => "http://drive.thunder.id/file/public/4/8/2015/12/04/09/1-a.jpg"
        "image_sm" => "http://drive.thunder.id/file/public/4/8/2015/12/04/09/1-a.jpg"
        "image_md" => "http://drive.thunder.id/file/public/4/8/2015/12/04/09/1-a.jpg"
        "image_lg" => "http://drive.thunder.id/file/public/4/8/2015/12/04/09/1-a-large.jpg"
        "varians" => array:3 [▼
          0 => array:12 [▼
            "id" => "1"
            "product_id" => "1"
            "sku" => "15643208"
            "size" => "15"
            "created_at" => "2015-12-03 19:50:11"
            "updated_at" => "2015-12-22 06:45:51"
            "deleted_at" => null
            "current_stock" => "0"
            "on_hold_stock" => "6"
            "inventory_stock" => "6"
            "reserved_stock" => "0"
            "packed_stock" => "0"
          ]
          1 => array:12 [▶]
          2 => array:12 [▶]
        ]
      ]
      1 => array:21 [▶]