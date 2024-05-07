# Generic Endpoint

This is the implementation for the Generic Endpoint. 
The logging is omitted from the sequence diagram, but all normal logging is done inside IntegrationHandler_INT.
Early exceptions handling is done directly in the Generic Endpoint

```mermaid
sequenceDiagram
Rest_Integration ->>IntegrationEndpoint_INT: GenericEndpoint(_integrationName,_company,_payload)
IntegrationEndpoint_INT ->>IntegrationSetup_Int: find(_integrationName)
IntegrationSetup_Int -->> IntegrationEndpoint_INT : Return The integration Setup
IntegrationEndpoint_INT ->>IntegrationSetup_Int: createIntegration(_company,_payload)
IntegrationSetup_Int -->> IntegrationEndpoint_INT : Return the integration instance
IntegrationEndpoint_INT ->>IntegrationHandler_INT:HandleEvent(integration)
IntegrationHandler_INT ->> IntegrationHandler_INT: HandleEventInternal
IntegrationHandler_INT -->> IntegrationEndpoint_INT : Return the result
IntegrationEndpoint_INT -->> Rest_Integration  : Return result

```

```mermaid
classDiagram
---
Title : Generic Endpoint Classes
---
class IntegrationEndpoint_INT { 
   +IntegrationReturnable_INT GenericEndpoint()
   +IntegrationReturnable_INT GetResult()
}
class IntegrationReturnable_INT {
   +str parmException()
   +str parmStacktrace()
   +str parmIndentifier()
}


``` 

# Inbound integration support



If you only need to use the loggin functionality there is no need to extend from a Integration Class.

Just use the method _IntegrationLogging_INT::ConstructFromValues
The _name does not need to exists in the table IntegrationSetup_INT

If you would like to use the generic endpoint or some of the more specific functionality you must extend an integration Class.

```mermaid
---
title: Inbound Integration Types
---
classDiagram
    Integration_INT <|-- IntegrationInbound_INT
    IntegrationInbound_INT <|-- IntegrationInboundAsyncPull_INT
    class Integration_INT{
       +str DefaultName()      
       +ClassId DataContractIdentifier()
    }

    class IntegrationInbound_INT{
       +IntegrationDirection_INT Direction()
    }
    class IntegrationInboundAsyncPull_INT{
       +int getReturnClassId()
    }
 
```

## Integration types
### Synchronous
Just needs to extend the IntegrationInbound_INT class and implement the method DataContractIdentifier.
See Class _IntegrationEndpointSample_INT_ for reference
### Asynchronous Push 
There is no speciel functions related to Asynchronous, other that a setting in the setup table
### Asynchronous Pull
Just needs to extend the IntegrationInboundAsyncPull_INT class and implment the method DataContractIdentifier and getReturnClassId