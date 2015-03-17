RQL is a functional style query syntax for use in REST API's.  RQL is introduced into an API call, conventionally with a `where=` query parameter in the API URL.  

Given an REST API that returns one or more _resources_ as an array of JSON objects, RQL filters that list of resources based on the values of the _fields_ in each JSON object in the resource array.

An RQL expression evaluates to boolean `true` or `false`. `true` indicates that the associated resource should be selected.

An example RQL call appended to a typical REST API URL would be:

	http://api.myhost.com/users?where=and(eq(name,'John'),gt(age,18))
	
This would query the users resource collection for all resources where the `name` field is `John` and the `age` field has a numeric value > `18`.  

RQL is is designed to be able to map to a variety of backend data sources by means of a _native binding_ to safely expose a subset of the native query language of the underlying database. It is designed for use with _relational data_.  Data is organized as _collections_ of _resources_.  A resource is equivalent to a database _document_ in no-SQL or _table row_ in SQL databases.  Each resource contains one or more _fields_, referred to as _columns_ in SQL databases.  Fields can contain _references_ to other resources.  

#### Encoding

RQL uses non-URI safe characters and so must be encoded to be URI safe before transmission. Spaces are allowed in the RQL expression, but not inside identifiers (operator or field names).

#### Identifiers 

Fields are referenced by their name, or _identifier_.  Field identifiers must start with an alpha character and then one or more alphanumeric characters.  An identifier can either be for a field or for another resource collection.  Each resource is assumed to have a unique _id_, conventionally in a field with the name `id`.

#### Types 

The syntax supports and range of data types.  These data types are a superset of those available in JSON & BSON, are mapped to equivalent data types in the underlying database where available.  Types that are not supported directly by JSON are encoded as JSON strings.

| RQL Type | JSON Type | .NET Type | BSON Type | RQL Example(s) |
| -------- | --------- | --------- | --------- | -------------- |
| Null | Null | Null | Null | null |
| Boolean | Boolean | Boolean | Boolean | true<br/>false |
| Integer | Number | Int32 | Number| 123<br/>-57 |
| Double | Number | Double | Number | 3.1415<br/>-0.17 |
| String | String | String | String | 'The quick brown fox' |
| Id | String | RqlId | ObjectId | $01abc57173deaf310e270 | 
| UTC DateTime | String | RqlDateTime | ISODate | @2013-11-01T17:15:30Z | 
| Tuple | Array | Array<br/>List&lt;T&gt; | Array | (10,15,20,25) |

All values in a tuple must be of the same type.

The RQL compiler for the native database will typically try to convert parameters to the correct underlying data type for the database field.

#### Sorting & Field Selection

As well as the query language itself, RQL provides parsers for _sorting_ with the `SortSpecParser` class, and _field selection_ with the `FieldSpecParser` class.  See the specific database driver bindings for more details.  By convention you add sorting with a `sortBy=` parameter and field selection with a `fields=` parameter.