##Loading an ODRL Policy
ODRL policy documents can be encoded in XML or JSON.  The library supports both.  The first step is to instantiate a `PolicyFactory`.  Once the `PolicyFactory` is created, we can create a `PolicyBuilder`:

     //build new PolicyFactory
     PolicyFactory factory = PolicyFactory.newPolicyFactory();
     //create new PolicyBuilder
     PolicyBuilder builder = factory.newPolicyBuilder();

Now that we have a `PolicyBuilder`, we can use methods to create a new `IOdrlDocument` instance. Use the `newDocument()` method There are several `parse` methods that support different input formats and streams, including `File`, `InputStream`, `URL`, and `Reader` that will handle file-based, stread-based, and in-memory ODRL data. 

###Creating a new Document (no parsing)
Using the PolicyBuilder:
    IOdrlDocument document = builder.newDocument();
