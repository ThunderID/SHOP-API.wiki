# SETTING INDEX

######  Route : 
> (base_url)/settings/{type}

######  Description : 
1. Method  => GET
2. Parameter => Type is in array [slider, policy, page, store]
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
	array:9 [▼
	  0 => array:8 [▼
	    "id" => "48"
	    "type" => "critical_stock"
	    "value" => "2"
	    "started_at" => "2015-12-03 01:45:00"
	    "ended_at" => null
	    "created_at" => "2015-12-12 07:53:28"
	    "updated_at" => "2015-12-12 07:53:28"
	    "deleted_at" => null
	  ]
	  1 => array:8 [▶]
	  2 => array:8 [▶]
	  3 => array:8 [▶]
	  4 => array:8 [▶]
	  5 => array:8 [▶]
	  6 => array:8 [▶]
	  7 => array:8 [▶]
	  8 => array:8 [▶]
	]

# SETTING STORE

######  Route : 
> (base_url)/setting/store

######  Description : 
1. Method  => POST
2. Parameter => access_token (check below)
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:9 [▼
	  "id" => "13"
	  "type" => "slider"
	  "value" => "{"title":{"title_active":"1","slider_title_location":"Top-Left","slider_title":"PRODUK TERLARIS KAMI"},"content":{"content_active":"1","slider_content_location":"Center-Left","slider_content":"BERSERAT RAPAT <br>DAN TIDAK MUDAH PANAS"},"button":{"button_active":"1","slider_button_location":"Bottom-Left","slider_button":"TAMBAHKAN DIKERANJANG","slider_button_url":"http:\/\/localhost:8000\/products"}}"
	  "started_at" => "2015-12-03 01:45:23"
	  "ended_at" => "2016-12-04 01:45:23"
	  "created_at" => "2015-12-03 18:45:23"
	  "updated_at" => "2015-12-03 18:45:23"
	  "deleted_at" => null
	  "images" => []
	]

# SETTING DETAIL

######  Route : 
> (base_url)/setting/{id}

######  Description : 
1. Method  => GET
2. Parameter => access_token (check below), type
3. Response => status, data(return parameter), message(if any).

######  Parameter Data : 
	array:8 [▼
	  "id" => "1"
	  "type" => "url"
	  "value" => "http://balin.id"
	  "started_at" => "2015-12-07 09:31:25"
	  "ended_at" => null
	  "created_at" => "2015-12-03 18:45:23"
	  "updated_at" => "2015-12-07 02:31:25"
	  "deleted_at" => null
	]