The RQL binding to MongoDB supports the following operators.

#### eq(`field`, `constant`)
Returns `true` where the value of `field` is equal (i.e. =) to the specified `value`, otherwise `false`.

	eq(name,'Mary')
	
Selects all resources where the name field is exactly equal to `'Mary'`

#### ne(`field`, `constant`)
Returns `true` where the value of `field` is not equal (i.e. !=) to the specified `value`, including resources that do not contain `field`, `false` otherwise.

	ne(qty,20)
	
Selects resources where the `qty` field is not 20 or the `qty` field is not present.

#### gt(`field`, `constant`)
Returns `true` where the value of `field` is greater than (i.e. >) the specified `value`, `false` otherwise.

	gt(qty,0)
	
Selects resources where the `qty` field is greater than `0`.

#### gte(`field`, `constant`)
Returns `true` where the value of `field` is greater than or equal (i.e. >=) the specified `constant`, `false` otherwise.

	gte(qty,1)
	
Selects resources where the `qty` field is greater than `1`.

#### lt(`field`, `constant`)
Returns `true` where the value of `field` is less than (i.e. <) the specified `constant`, `false` otherwise.

	lt(prob,1.0)
	
Selects resources where the `prob` field is less than `99`.

#### lte(`field`, `constant`)
Returns `true` where the value of `field` is less than or equal to (i.e. <=) the specified `constant`, `false` otherwise.

	lte(angle,3.14)
	
Selects resources where the `angle` field is less or equal to `3.14`.

#### in(`field`, `tuple`)
If `field` _is not_ an array, `in` returns `true` where the value of `field` equals any value in the `tuple`, `false` otherwise.

	in(price,(0.99, 1.99, 2.99))
	
Selects resources where the `price` field is `0.99`, `1.99` or `2.99`.

If `field` _is_ an array, then `in` returns `true` for resources for which `field` holds an array with at least one element from `tuple`, `false` otherwise.

	in(colors,('red','green'))
	
Selects resources whose `colors` array field contains either `'red'` or `'green'`.

#### nin(`field`, `tuple`)
If `field` _is not_ an array, `nin` returns `true` where the value of `field` does not equal any value in the `tuple`, or does not exist in the resource, `false` otherwise.

	nin(qty,(0,1,2))
	
Selects resources where the `qty` field is not `0`, `1` or `2`.

If `field` _is_ an array, then `nin` returns `true` whose `field` holds an array with no elements from `tuple`, `false` otherwise.

	nin(colors,('red','green'))
	
Selects resources whose `colors` array field does not contain `'red'` or `'green'`.

#### all(`field`, `tuple`)
Returns `true` where the array `field` contains all the values in the `tuple` in any order, `false` otherwise.

	all(tags,('paper','book','magazine'))
	
Selects resources where the `tags` contains `'paper'`, `'book'` and `'magazine'`.

#### and(`expr1`, `expr2`, …, `exprN`)
Returns `true` if _all_ the `expr`'s evaluate to `true`, or are the constant value `true`, `false` otherwise.

#### or(`expr1`, `expr2`, …, `exprN`)
Returns `true` if _any_ of the `expr`'s evaluate to `true`, or are the constant value `true`, `false` otherwise.

#### inquery(`field`, `resource`, `expr`)
`inquery` is a simple mechanism for doing _database joins_ across multiple resources that reference each other.

`inquery` performs an RQL query on another resource and returns a tuple of the the unique id's for those resources.  

Then, if `field` _is not_ an array and contains a resource id, `inquery` returns `true` if the field contains an id in the tuple, otherwise `false`.

	inquery(place, places, eq(region,'Seattle'))
	
Selects resources where the `region` field referenced by the `place` field is equal to `'Seattle'`.

If `field` _is_ an array, then `inquery` returns `true` for resources for which `field` holds an array with at least one element from `tuple`, `false` otherwise.

	inquery(myblogs, userblogs, in(tags, ('cooking')))
	
Selects resources where the `userblogs` resources referenced by the `myblogs` field contain a `tags` array field containing an element `cooking`.

#### starts(`field`, `string`)
Returns `true` if the `field` contains a word that starts with `string`, `false` otherwise.  _The match is case insensitive._

	starts(desc, 'Jo')
	
Returns resources if the `desc` field contains any words that start with the letters `'Jo'`

#### exists(`field`)
Returns `true` if the `field` exists in a resource, `false` otherwise.

	exists(password)
	
Returns resources that have a `passwords` field.

#### size(`field`, `num_elements`)
Returns `true` if the `field` is an array and contains exactly `num_elements`, `false` otherwise.

	size(items, 1)
	
Returns all resources with an `item` array field that is of size `1`.
