### Request Objects

Found in the entities package, a request object is a plain old Scala class that represents the variables to be fed into a Scenario to enable the HTTP call to be directed at the correct target. It has three distinct constructors, but because it only contains Scala it is still mutable at run time and thus the properties can be set and reset on the fly.

    RequestObject(description, target, header, status)
    RequestObject(description, target, header, body, status)
    RequestObject(description, target, header, body, status, object)

Where:

    description = the message to display in the Gatling Console
    target = the endpoint for the HTTP request
    header = A mutable map of headers in key-value form
    body = a string representation of the body of the request
    status = the expected HTTP status to be returned from the endpoint

A sample use case might be:

    val headers = new mutable.HashMap[String, String]
    val req = new RequestObject("Test my endpoint", "/payload", headers, 200)

This would tell the Scenario that it should send a call to the payload endpoint with an empty header and expect a 200 (OK) response. The test would be reported in the console by Gatling using the phrase "Test my endpoint".


### Requests

Thunderbolt exposes an abstract base class called BaseRequest, which contains the constructors for the various types of HTTP calls. Because BaseRequest contains both Scala and Gatling, the Gatling DSL causes any inheriting class to be immutable after it has been instantiated. The following HTTP Verbs are available to be used:

* DELETE
* GET
* HEAD
* OPTION
* PATCH
* POST
* PUT

The BaseRequest class contains a method 'makeRequest' which takes a call type parameter from the CallType enumeration. This builds an HttpRequestBuilder object that can be used in a Simulation to hit the endpoint from the RequestObject.

The simplest request would be a get to and endpoint with no additional parameters of validation. This is very easy to achieve:

    val request: HttpRequestBuilder = makeRequest(CallType.Get)