Welcome to the fastspring-webhooks wiki!

This page briefly introduces concepts needed to get started with processing FastSpring webhooks within your project. 
# Overview

Webhooks can be easily imagined as event notifications, emitted by an event producer - in this case, the FastSpring. These event notifications are transferred as JSON objects, carried by the HTTP protocol, to the predefined web endpoints - event message consumers. 

All webhooks share the same structure:
 * common header and
 * event-specific message payload. 

The clear structure of webhooks was the reason why we have introduced a class hierarchy to model them:

[[images/Webhooks.png]]

The base class of all webhook events, the _WebHookEvent_, defines attributes common for all types of events. On the other hand, each subclass shown in the diagram defines its own specific payload and refers to a particular event kind. 

Webhook events are always encapsulated within the _Notification_ structure. 

In order to make event processing an easy task for the consuming application, we have defined _EventVisitor_ interface that needs to be implemented by a webhook consumer. Following the Visitor design pattern, it defines a method for processing each concrete _WebHookEvent_. 

As an example, please see the diagram below, showing the definition of _SubscriptionActivatedEvent_: 

[[images/SubscriptionActivatedWebHook.png]]

The _SubscriptionActivatedEvent_ simply subclasses _WebHookEvent_ and defines template substitution relation that specifies _SubscriptionActivatedPayload_ as the payload of this particular kind of event. 

For more information, do not hesitate to contact us or to browse the model and the source code of the project. 
