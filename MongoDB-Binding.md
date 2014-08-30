The RQL binding to MongoDB supports the following operators and the MongoDB _dot notation_.

#### Naming
The MongoDB field `_id` (which is always present in documents) maps to the resource field `id`.  Identifiers used in RQL are case _insensitive_, even though MongoDB fields are case sensitive.

#### Dot Notation

The MongoDB compiler supports MongoDB's  _dot notation_ when for field identifiers. A dot (`.`) can be placed in an identifier to indicate a sub-document identifier or array index.  

	eq(address.town, "Seattle")
	
Selects all resources with an `address` field which is a document containing a `town` field (assuming the existence of an `eq` operator which tests a field for equality with a value.)  

	eq(favorite.1,'Tomatoes')
	
Selects all resources with a `favorites` field that is an array an has a second element that is equal to `Tomatoes`

	exists(aliases.0)
	
Would select all resources with an `aliases` field that is an array and contains at least one element (element `0`)

#### Operators

##### eq(`field`, `constant`)
Returns `true` where the value of `field` is equal (i.e. =) to the specified `value`, otherwise `false`.

	eq(name,'Mary')
	
Selects all resources where the name field is exactly equal to `'Mary'`

##### ne(`field`, `constant`)
Returns `true` where the value of `field` is not equal (i.e. !=) to the specified `value`, including resources that do not contain `field`, `false` otherwise.

	ne(qty,20)
	
Selects resources where the `qty` field is not 20 or the `qty` field is not present.

##### gt(`field`, `constant`)
Returns `true` where the value of `field` is greater than (i.e. >) the specified `value`, `false` otherwise.

	gt(qty,0)
	
Selects resources where the `qty` field is greater than `0`.

##### gte(`field`, `constant`)
Returns `true` where the value of `field` is greater than or equal (i.e. >=) the specified `constant`, `false` otherwise.

	gte(qty,1)
	
Selects resources where the `qty` field is greater than `1`.

##### lt(`field`, `constant`)
Returns `true` where the value of `field` is less than (i.e. <) the specified `constant`, `false` otherwise.

	lt(prob,1.0)
	
Selects resources where the `prob` field is less than `99`.

##### lte(`field`, `constant`)
Returns `true` where the value of `field` is less than or equal to (i.e. <=) the specified `constant`, `false` otherwise.

	lte(angle,3.14)
	
Selects resources where the `angle` field is less or equal to `3.14`.

##### in(`field`, `tuple`)
If `field` _is not_ an array, `in` returns `true` where the value of `field` equals any value in the `tuple`, `false` otherwise.

	in(price,(0.99, 1.99, 2.99))
	
Selects resources where the `price` field is `0.99`, `1.99` or `2.99`.

If `field` _is_ an array, then `in` returns `true` for resources for which `field` holds an array with at least one element from `tuple`, `false` otherwise.

	in(colors,('red','green'))
	
Selects resources whose `colors` array field contains either `'red'` or `'green'`.

##### nin(`field`, `tuple`)
If `field` _is not_ an array, `nin` returns `true` where the value of `field` does not equal any value in the `tuple`, or does not exist in the resource, `false` otherwise.

	nin(qty,(0,1,2))
	
Selects resources where the `qty` field is not `0`, `1` or `2`.

If `field` _is_ an array, then `nin` returns `true` whose `field` holds an array with no elements from `tuple`, `false` otherwise.

	nin(colors,('red','green'))
	
Selects resources whose `colors` array field does not contain `'red'` or `'green'`.

##### all(`field`, `tuple`)
Returns `true` where the array `field` contains all the values in the `tuple` in any order, `false` otherwise.

	all(tags,('paper','book','magazine'))
	
Selects resources where the `tags` contains `'paper'`, `'book'` and `'magazine'`.

##### and(`expr1`, `expr2`, …, `exprN`)
Returns `true` if _all_ the `expr`'s evaluate to `true`, or are the constant value `true`, `false` otherwise.

##### or(`expr1`, `expr2`, …, `exprN`)
Returns `true` if _any_ of the `expr`'s evaluate to `true`, or are the constant value `true`, `false` otherwise.

##### like(`field`, `string`)
Returns `true` if the `field` contains a word that starts with `string`, `false` otherwise.  The match is case _sensitive_.

	like(desc, 'Jo')
	
Returns resources if the `desc` field contains any words that start with the letters `'Jo'`

##### ilike(`field`, `string`)
Returns `true` if the `field` contains a word that starts with `string`, `false` otherwise.  The match is case _insensitive_.

	ilike(desc, 'Jo')
	
Returns resources if the `desc` field contains any words that start with the letters `'Jo'`

##### exists(`field`)
Returns `true` if the `field` exists in a resource, `false` otherwise.

	exists(password)
	
Returns resources that have a `passwords` field.

##### size(`field`, `num_elements`)
Returns `true` if the `field` is an array and contains exactly `num_elements`, `false` otherwise.

	size(items, 1)
	
Returns all resources with an `item` array field that is of size `1`.

#### Sorting

The sorting parameter in the MongoDB binding has the following syntax:

    name(1),age(-1)

The syntax is the name of the field and 1 for ascending, -1 for descending.  This would request the results by sorted by name in ascending order, then age in descending order.  No specified sort order returns the resources in `$natural` order, or you can specify `$natural(1)`.

See [MongoDB cursor.sort()](http://docs.mongodb.org/manual/reference/method/cursor.sort/) for more details and restrictions imposed by the MongoDB.

#### Fields

The field selection parameter (called a _projection query in MongoDB) in the MongoDB binding has the following syntax:

    name(1),age(1),shoeSize(1)

The syntax is the name of the field, 1 for inclusion and 0 for exclusion.  This example would include just these three fields in the results.

See [MongoDB collection.find()](http://docs.mongodb.org/manual/reference/method/db.collection.find/) for more details and restrictions for projection queries.
