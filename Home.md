Welcome to the fastspring-webhooks wiki!

This page briefly introduces concepts needed to get started with processing FastSpring webhooks within your project. 
# Overview

Webhooks can be easily imagined as event notifications, emitted by an event producer - in this case, the FastSpring. These event notifications are transferred as JSON objects, carried by the HTTP protocol, to the predefined web endpoints - event message consumers. 

All webhooks share the same structure:
 * common header and
 * even -specific message payload. 

The clear structure of webhooks was the reason why we have introduced a class hierarchy to model them.

[[images/Webhooks.png]]


The base class of all webhook events, the _WebHookEvent_, defines attributes common for all event kinds. On the other hand, each subclass shown in the diagram defines its own specific payload and targets a particular event kind. 

As an example, please see the diagram below, showing the definition of _SubscriptionActivatedEvent_. 

[[images/SubscriptionActivatedWebHook.png]]
