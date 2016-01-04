# PRODUCT INDEX

######  Route : 
> (base_url)/products

######  Description : 
1. Method  => GET
2. Parameter => (check below)
3. Searchable => (check below)
4. Response => status, data(check below), message(if any).

######  Parameter Data : 
> {
    "access_token": "qx2rjNA4Fm6O4yFDIrQaakO3DkLoDx8jQ71Aznad",
    "search": {
        "labelname": "new item"
    }
}

######  Searchable Data : 
* Labelname

######  Response Data : 
    array:3 [▼
      0 => array:21 [▼
        "id" => "1"
        "name" => "Hem Batik Agni"
        "upc" => "25640213"
        "slug" => "hem-batik-agni"
        "description" => "{"description":"<p>cek<br><\/p>","fit":"<p>cek<br><\/p>"}"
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
      2 => array:21 [▶]
    ]

# PRODUCT STORE

######  Route : 
> (base_url)/product/store

######  Description : 
1. Method  => POST
2. Parameter => access_token (check below)
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
    array:26 [▼
      "id" => "1"
      "name" => "Hem Batik Agni"
      "upc" => "25640213"
      "slug" => "hem-batik-agni"
      "description" => "{"description":"<p>cek<br><\/p>","fit":"<p>cek<br><\/p>"}"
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
      "categories" => array:1 [▼
        0 => array:10 [▼
          "id" => "1"
          "category_id" => "0"
          "type" => "category"
          "path" => "1"
          "slug" => "batik-cap"
          "name" => "Batik Cap"
          "created_at" => "2015-12-03 19:29:56"
          "updated_at" => "2015-12-03 19:29:56"
          "deleted_at" => null
          "pivot" => array:2 [▶]
        ]
      ]
      "tags" => array:1 [▼
        0 => array:10 [▼
          "id" => "3"
          "category_id" => "2"
          "type" => "tag"
          "path" => "2"
          "slug" => "lengan-pendek"
          "name" => "Pendek"
          "created_at" => "2015-12-03 19:31:47"
          "updated_at" => "2015-12-07 04:56:52"
          "deleted_at" => null
          "pivot" => array:2 [▶]
        ]
      ]
      "labels" => []
      "images" => array:6 [▼
        0 => array:12 [▼
          "id" => "26"
          "imageable_id" => "1"
          "imageable_type" => "App\Models\Product"
          "thumbnail" => "http://drive.thunder.id/file/public/4/8/2015/12/04/09/1-a.jpg"
          "image_xs" => "http://drive.thunder.id/file/public/4/8/2015/12/04/09/1-a.jpg"
          "image_sm" => "http://drive.thunder.id/file/public/4/8/2015/12/04/09/1-a.jpg"
          "image_md" => "http://drive.thunder.id/file/public/4/8/2015/12/04/09/1-a.jpg"
          "image_lg" => "http://drive.thunder.id/file/public/4/8/2015/12/04/09/1-a-large.jpg"
          "is_default" => "1"
          "created_at" => "2015-12-22 06:35:28"
          "updated_at" => "2015-12-22 06:35:28"
          "deleted_at" => null
        ]
        1 => array:12 [▶]
        2 => array:12 [▶]
        3 => array:12 [▶]
        4 => array:12 [▶]
        5 => array:12 [▶]
      ]
      "prices" => array:1 [▼
        0 => array:8 [▼
          "id" => "5"
          "product_id" => "1"
          "price" => "299000"
          "promo_price" => "0"
          "started_at" => "2015-12-04 12:00:00"
          "created_at" => "2015-12-03 23:31:55"
          "updated_at" => "2015-12-03 23:31:55"
          "deleted_at" => null
        ]
      ]
    ]


# PRODUCT DETAIL

######  Route : 
> (base_url)/product/{id}

######  Description : 
1. Method  => GET
2. Parameter => ['access_token' => 'xxx', 'product' => $array_of_parameter_data]
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
    array:26 [▼
      "id" => "1"
      "name" => "Hem Batik Agni"
      "upc" => "25640213"
      "slug" => "hem-batik-agni"
      "description" => "{"description":"<p>cek<br><\/p>","fit":"<p>cek<br><\/p>"}"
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
      "categories" => array:1 [▼
        0 => array:10 [▼
          "id" => "1"
          "category_id" => "0"
          "type" => "category"
          "path" => "1"
          "slug" => "batik-cap"
          "name" => "Batik Cap"
          "created_at" => "2015-12-03 19:29:56"
          "updated_at" => "2015-12-03 19:29:56"
          "deleted_at" => null
          "pivot" => array:2 [▶]
        ]
      ]
      "tags" => array:1 [▼
        0 => array:10 [▼
          "id" => "3"
          "category_id" => "2"
          "type" => "tag"
          "path" => "2"
          "slug" => "lengan-pendek"
          "name" => "Pendek"
          "created_at" => "2015-12-03 19:31:47"
          "updated_at" => "2015-12-07 04:56:52"
          "deleted_at" => null
          "pivot" => array:2 [▶]
        ]
      ]
      "labels" => []
      "images" => array:6 [▼
        0 => array:12 [▼
          "id" => "26"
          "imageable_id" => "1"
          "imageable_type" => "App\Models\Product"
          "thumbnail" => "http://drive.thunder.id/file/public/4/8/2015/12/04/09/1-a.jpg"
          "image_xs" => "http://drive.thunder.id/file/public/4/8/2015/12/04/09/1-a.jpg"
          "image_sm" => "http://drive.thunder.id/file/public/4/8/2015/12/04/09/1-a.jpg"
          "image_md" => "http://drive.thunder.id/file/public/4/8/2015/12/04/09/1-a.jpg"
          "image_lg" => "http://drive.thunder.id/file/public/4/8/2015/12/04/09/1-a-large.jpg"
          "is_default" => "1"
          "created_at" => "2015-12-22 06:35:28"
          "updated_at" => "2015-12-22 06:35:28"
          "deleted_at" => null
        ]
        1 => array:12 [▶]
        2 => array:12 [▶]
        3 => array:12 [▶]
        4 => array:12 [▶]
        5 => array:12 [▶]
      ]
      "prices" => array:1 [▼
        0 => array:8 [▼
          "id" => "5"
          "product_id" => "1"
          "price" => "299000"
          "promo_price" => "0"
          "started_at" => "2015-12-04 12:00:00"
          "created_at" => "2015-12-03 23:31:55"
          "updated_at" => "2015-12-03 23:31:55"
          "deleted_at" => null
        ]
      ]
    ]

# PRODUCT DELETE

######  Route : 
> (base_url)/product/delete/{id}

######  Description : 
1. Method  => DELETE
2. Parameter => (check below)
3. Response => status, data(detail), message(if any).
