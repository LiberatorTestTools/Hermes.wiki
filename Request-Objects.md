Found in the entities package, a request object is a plain old Scala class that represents the variables to be fed into a Scenario to enable the HTTP call to be directed at the correct target. It has three distinct constructors, but because it only contains Scala it is still mutable at run time and thus the properties can be set and reset on the fly.

`RequestObject(description, target, header, status)`
`RequestObject(description, target, header, body, status)`
`RequestObject(description, target, header, body, status, object)`

A sample use case might be:

`var headers = new mutable.HashMap[String, String]`
`var req = new RequestObject("Test my endpoint", "/payload", headers, 200)`