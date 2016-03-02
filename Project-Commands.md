###create-product###
Create a new Product in PNC.
#####Required Parameters#####
- Product name: Name for the new Product

#####Optional Parameters#####
- Description (-d / --description): Description of the new Product.
- Abbreviation (-a / --abbreviation): Official abbreviation or short name of the new Product.
- Product Code (-p / --product-code): Product Code for the new Product.
- PGM System Name (-sn / --pgm-system-name): PGM System Name for the new Product.
- Product version IDs (-pvids / --product-version-ids): Space separated list of Product Version IDs to associate with the new Product. Example: -pvids 1 2 3 4 would associate the new Product with Product Version IDs 1 through 4.

```
[[thauser] [16:54:47] ~]$pnc create-product 'test_product_name' -d 'test-description here' -a 'tp' -p 'tpp' -sn 'test'
{'abbreviation': 'tp',
 'description': 'test-description here',
 'id': 2,
 'name': 'test_product_name',
 'pgm_system_name': 'test',
 'product_code': 'tpp',
 'product_version_ids': []}
```

###update-product###
Update an existing product with new values for the given fields.
#####Required Parameters#####
- Product id: ID of the product to modify

#####Optional Parameters#####
- Description (-d / --description): New description.
- Abbreviation (-a / --abbreviation): New abbreviation.
- Product code (-p / --product-code): New product code.
- PGM System Name (-sn / --pgm-system-name): New PGM system name.


###get-product###
Retrieve JSON payload about a specific product.
#####Required Parameters#####
This command requires one of the following:
- Product ID (-i /--id)
- Product Name (-n / --name)
```
[[thauser] [17:10:48] ~]$pnc get-product -i 2
{'abbreviation': 'tp',
 'description': 'test-description here',
 'id': 2,
 'name': 'test_product_name',
 'pgm_system_name': 'test',
 'product_code': 'tpp',
 'product_version_ids': []}
```

###list-products###
Lists all products in this PNC instance.

#####Optional Parameters#####
- Page size (-p / --page-size): The maximum amount of Build Configurations that will be returned per "page". Default 200.
- Sort (-s / --sort): RSQL query to define the order of returned Build Configurations
- Query (-q): RSQL query to filter returned results 

```
[[thauser] [17:11:38] ~]$pnc list-products
{'abbreviation': 'PNC',
 'description': 'Example Product for Project Newcastle Demo',
 'id': 1,
 'name': 'Project Newcastle Demo Product',
 'pgm_system_name': 'newcastle',
 'product_code': 'PNC',
 'product_version_ids': [1]}
{'abbreviation': 'tp',
 'description': 'test-description here',
 'id': 2,
 'name': 'test_product_name',
 'pgm_system_name': 'test',
 'product_code': 'tpp',
 'product_version_ids': []}
```
