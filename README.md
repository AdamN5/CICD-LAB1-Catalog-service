# Lab 9 - Mockito and MockMvc

# Running the tests

Run **test** in the Maven panel.

# Reflection

**1.**
@Mock just makes a fake object with Mockito. @MockitoBean puts a fake bean into the Spring context so the controller uses it.

**2.**
ProductService uses both of them, so I mocked both to test only the service and not the database.

**3.**
It only shows the request worked, not that the right products came back, so I checked the JSON too.

**4.**
To make sure a product doesn't get saved when the category is invalid.

**5.**
No, because the repository is mocked and the query never runs. You'd need an integration test with the real database.