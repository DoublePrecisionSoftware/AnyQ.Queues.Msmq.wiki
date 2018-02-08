## `MsmqJobQueueFactory`

```csharp
public class AnyQ.Queues.Msmq.MsmqJobQueueFactory
    : IJobQueueFactory

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `JobQueue` | Create(`String` queueId) |  | 
| `JobQueue` | Create(`HandlerConfiguration` handlerConfiguration) |  | 


## `MsmqMessage`

Represents an MSMQ message
```csharp
public class AnyQ.Queues.Msmq.MsmqMessage
    : IMessage

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Stream` | BodyStream | `System.IO.Stream` containing the message data | 
| `String` | Id | Unique identifier for this message | 
| `String` | Label | Human-readable label for the message | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Message` | ToMessage() | Create a new `System.Messaging.Message` instance from this object | 


## `MsmqMessageFactory`

Provides methods for creating `AnyQ.Queues.Msmq.MsmqMessage` objects
```csharp
public class AnyQ.Queues.Msmq.MsmqMessageFactory
    : IMessageFactory

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IMessage` | Create(`Stream` bodyStream, `String` label) | Creates a new `AnyQ.Queues.Msmq.MsmqMessage` from the specified stream | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IMessage` | CreateMessage(`String` body, `String` label) | Creates a new `AnyQ.Queues.Msmq.MsmqMessage` from the specified stream | 
| `IMessage` | CreateMessage(`Stream` bodyStream, `String` label) | Creates a new `AnyQ.Queues.Msmq.MsmqMessage` from the specified stream | 


## `MsmqMessageQueue`

Represents an MSMQ queue
```csharp
public class AnyQ.Queues.Msmq.MsmqMessageQueue
    : IMessageQueue, IDisposable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Id | Unique identifier for the queue | 
| `String` | Name | Label of the queue | 


Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `EventHandler<ReceivedMessageEventArgs>` | ReceivedMessage | Raised when a message arrives on the queue | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | BeginReceive() | Begins listening to the queue | 
| `void` | DeleteMessage(`String` messageId) | Delete a specific message from the queue | 
| `void` | Dispose(`Boolean` disposing) | Release all resources used by the `AnyQ.Queues.Msmq.MsmqMessageQueue` | 
| `void` | Dispose() | Release all resources used by the `AnyQ.Queues.Msmq.MsmqMessageQueue` | 
| `void` | EndRecieve() | Closes the queue | 
| `IMessage` | GetMessage(`String` messageId) | Returns a specific message from the queue | 
| `IEnumerable<IMessage>` | GetMessages() | Returns all messages from the queue | 
| `void` | Purge() | Delete all messages from the queue | 
| `void` | Receive(`String` messageId) | Receives a message by Id and fires `AnyQ.Queues.Msmq.MsmqMessageQueue.ReceivedMessage` | 
| `void` | Receive() | Receives a message by Id and fires `AnyQ.Queues.Msmq.MsmqMessageQueue.ReceivedMessage` | 
| `IMessage` | Send(`IMessage` message) | Add the specified message to the queue | 


## `MsmqMessageQueueFactory`

Represents a factory for creating MSMQ Message queues
```csharp
public class AnyQ.Queues.Msmq.MsmqMessageQueueFactory
    : IMessageQueueFactory

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IMessageQueue` | Create(`QueueCreationOptions` options) | Creates a new instance of the `AnyQ.Queues.Msmq.MsmqMessageQueue` class for the specified queueId | 
| `Boolean` | Exists(`String` queueId) | Returns true if a queue with the specified `queueId` exists | 