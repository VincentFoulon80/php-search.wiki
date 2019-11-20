# v0.6

## Notice: Undefined index : [field]
### Index.php line 474 (487 on 0.6.5)
This error occurs when you have a schema with a non-list array field. In this case, check your document if you are missing data in this field. Non-list arrays are considered as required data so you must give it at least empty strings.