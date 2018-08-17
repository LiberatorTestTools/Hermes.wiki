### Query Parameters

In the world of API endpoints, there are calls that include additional information in the form of query parameters.

    http://www.domain.com/endpoint?variable=value

These can be added to a Request in what is commonly referred to as a '_fluent_' style, i.e. each command can be added in one long statement. For example:

    val request: HttpRequestBuilder = makeRequest(CallType.Get).queryParam("variable", "value")

For multiple query parameters, we would simply append further query parameters using dot notation:

    http://www.domain.com/endpoint?variable=value;variable2=value2;variable3=value3
    
    val request: HttpRequestBuilder = makeRequest(CallType.Get)
        .queryParam("variable", "value").queryParam("variable2", "value2").queryParam("variable3", "value3")