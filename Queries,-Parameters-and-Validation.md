### Query Parameters

In the world of API endpoints, there are calls that include additional information in the form of query parameters.

    http://www.domain.com/endpoint?variable=value

These can be added to a Request in what is commonly referred to as a '_fluent_' style, i.e. each command can be added in one long statement. For example:

    val request: HttpRequestBuilder = makeRequest(CallType.Get).queryParam("variable", "value")

For multiple query parameters, there are a number of different calls that can be made. For example, we can simply append further query parameters using dot notation.

    http://www.domain.com/endpoint?variable=value&variable2=value2&variable3=value3
    
    val request: HttpRequestBuilder = makeRequest(CallType.Get)
        .queryParam("variable", "value")
        .queryParam("variable2", "value2")
        .queryParam("variable3", "value3")

Some query parameters can have multiple values and this can be handled by changing the call in the above example from queryParam to multivaluedQueryParam.

    http://www.domain.com/endpoint?variable=value&variable=value2

    val request: HttpRequestBuilder = makeRequest(CallType.Get)
        .multivaluedQueryParam("variable", session => Seq("value", "value2"))

We can also send in a Seq or a Map of key-value pairs. If we have a large number of parameters, it is often easier to prepare the Seq or Map in advance rather than cluttering the request call.

    val qpSeq = Seq(("variable", "value"), ("variable2", "value2"))
    val request: HttpRequestBuilder = makeRequest(CallType.Get).queryParamSeq(qpSeq)
    
    val qpMap - Map("variable" -> "value", "variable2" -> "value2")
    val request: HttpRequestBuilder = makeRequest(CallType.Get).queryParamMap(qpMap)

### Adding a Body

A body can be added to a request that wasn't defined at instantiation time in the RequestObject by adding it to the HttpRequestBuilder within the scenario definition.

