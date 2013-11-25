https://apigee.com/trycoon/embed/console/jel

https://apigee.com/trycoon/embed/console/jel

How a REST-call is constructed
/[domain]/[resource]/[param1-value]?[parameter=parameterValue]&[parameter=parameterValue]

Simple call upon a resource returns a collection of this resource, in this case a array of users.
/user/users

To be more specific a query could be provided as a parameter to specify we are only interested in user with id equals to 10.
/user/users?id=10

More parameters could be provided to some resources to narrow down what we are interested in.
/user/users?firstName=donald&lastName=duck&species=duck

A parameter could also be part of the path, but only one could be used in the path. Normally it refers to the Id of the resource. In this case we are requesting information about user with id=10.
/user/users/10

If we have more parameters they have to be part of a query, like this. We are requesting the full information about user with id=10.
/user/users/10?info=full

When working with collections that should be returned, range-queries, paging, and sort-order is supported.

The reserved words "skip" and "take" are used to support paging within the resource. Skip tells the API how many entities ignore, starting from the beginning, and "take" tells the API how many entities we are interested in there after. In this example we get back user 31 to 40.
/user/users?skip=30&take=10

Paging using Javascript code could look like this.
var pageNumber = 3;
var numberOfObjectsPerPage = 10;
var restUri='/user/users?skip=' + (numberOfObjectsPerPage * pageNumber) + '&take=' + numberOfObjectsPerPage

A shorthand version of paging exists that is very powerful, be can only be used on the "id"-field of the entity. Example, this gives us user with id=1 and user with id=2 and users with id 4 through 8 and user with id=10.
/user/users/1,2,4-8,10

/user/users/10;/user/users/11



/domain/resource1/param1?param2=value&select=~id,firstname;/domain/resource1/~id