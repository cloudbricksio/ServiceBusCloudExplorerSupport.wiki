# Service Bus Message Interface

The following table describes the interface of the message to be sent to Service Bus. [(Source)](https://docs.microsoft.com/en-us/javascript/api/@azure/service-bus/servicebusmessage?view=azure-node-latest)

<table class="nameValue table table-sm table-stacked-mobile" aria-label="Properties">
<tbody><tr>
	<td class="is-one-third-width-tablet"><a href="https://docs.microsoft.com/en-us/javascript/api/@azure/service-bus/servicebusmessage?view=azure-node-latest#@azure-service-bus-servicebusmessage-applicationproperties" data-linktype="self-bookmark">application<wbr>Properties</a></td>
	<td><p>The application specific properties which can be
used for custom message metadata.</p>
</td>
</tr><tr>
	<td class="is-one-third-width-tablet"><a href="https://docs.microsoft.com/en-us/javascript/api/@azure/service-bus/servicebusmessage?view=azure-node-latest#@azure-service-bus-servicebusmessage-body" data-linktype="self-bookmark">body</a></td>
	<td><p>The message body that needs to be sent or is received.</p>
</td>
</tr><tr>
	<td class="is-one-third-width-tablet"><a href="https://docs.microsoft.com/en-us/javascript/api/@azure/service-bus/servicebusmessage?view=azure-node-latest#@azure-service-bus-servicebusmessage-contenttype" data-linktype="self-bookmark">content<wbr>Type</a></td>
	<td><p>The content type of the message. Optionally describes
the payload of the message, with a descriptor following the format of RFC2045, Section 5, for
example "application/json".</p>
</td>
</tr><tr>
	<td class="is-one-third-width-tablet"><a href="https://docs.microsoft.com/en-us/javascript/api/@azure/service-bus/servicebusmessage?view=azure-node-latest#@azure-service-bus-servicebusmessage-correlationid" data-linktype="self-bookmark">correlation<wbr>Id</a></td>
	<td><p>The correlation identifier that allows an
application to specify a context for the message for the purposes of correlation, for example
reflecting the MessageId of a message that is being replied to.
See <a href="/en-us/azure/service-bus-messaging/service-bus-messages-payloads#message-routing-and-correlation" data-linktype="absolute-path">| Message Routing and Correlation</a>.</p>
</td>
</tr><tr>
	<td class="is-one-third-width-tablet"><a href="https://docs.microsoft.com/en-us/javascript/api/@azure/service-bus/servicebusmessage?view=azure-node-latest#@azure-service-bus-servicebusmessage-messageid" data-linktype="self-bookmark">message<wbr>Id</a></td>
	<td><p>The message identifier is an
application-defined value that uniquely identifies the message and its payload.
Note: Numbers that are not whole integers are not allowed.</p>
</td>
</tr><tr>
	<td class="is-one-third-width-tablet"><a href="https://docs.microsoft.com/en-us/javascript/api/@azure/service-bus/servicebusmessage?view=azure-node-latest#@azure-service-bus-servicebusmessage-partitionkey" data-linktype="self-bookmark">partition<wbr>Key</a></td>
	<td><p>The partition key for sending a message to a partitioned entity.
Maximum length is 128 characters. For <a href="/en-us/azure/service-bus-messaging/service-bus-partitioning" data-linktype="absolute-path">| partitioned entities</a>,
setting this value enables assigning related messages to the same internal partition,
so that submission sequence order is correctly recorded. The partition is chosen by a hash
function over this value and cannot be chosen directly.</p>
<ul>
<li>For session-aware entities, the <code>sessionId</code> property overrides this value.</li>
<li>For non partitioned entities, partition key will be ignored</li>
</ul>
</td>
</tr><tr>
	<td class="is-one-third-width-tablet"><a href="https://docs.microsoft.com/en-us/javascript/api/@azure/service-bus/servicebusmessage?view=azure-node-latest#@azure-service-bus-servicebusmessage-replyto" data-linktype="self-bookmark">reply<wbr>To</a></td>
	<td><p>The address of an entity to send replies to. This optional and
application-defined value is a standard way to express a reply path to the receiver of the
message. When a sender expects a reply, it sets the value to the absolute or relative path of
the queue or topic it expects the reply to be sent to. See
<a href="/en-us/azure/service-bus-messaging/service-bus-messages-payloads#message-routing-and-correlation" data-linktype="absolute-path">| Message Routing and Correlation</a>.</p>
</td>
</tr><tr>
	<td class="is-one-third-width-tablet"><a href="https://docs.microsoft.com/en-us/javascript/api/@azure/service-bus/servicebusmessage?view=azure-node-latest#@azure-service-bus-servicebusmessage-replytosessionid" data-linktype="self-bookmark">reply<wbr>ToSession<wbr>Id</a></td>
	<td><p>The session identifier augmenting the <code>replyTo</code> address.
Maximum length is 128 characters. This value augments the ReplyTo information and specifies
which SessionId should be set for the reply when sent to the reply entity.
See <a href="/en-us/azure/service-bus-messaging/service-bus-messages-payloads#message-routing-and-correlation" data-linktype="absolute-path">| Message Routing and Correlation</a>.</p>
</td>
</tr><tr>
	<td class="is-one-third-width-tablet"><a href="https://docs.microsoft.com/en-us/javascript/api/@azure/service-bus/servicebusmessage?view=azure-node-latest#@azure-service-bus-servicebusmessage-scheduledenqueuetimeutc" data-linktype="self-bookmark">scheduled<wbr>Enqueue<wbr>Time<wbr>Utc</a></td>
	<td><p>The date and time in UTC at which the message will
be enqueued. This property returns the time in UTC; when setting the property, the
supplied DateTime value must also be in UTC. This value is for delayed message sending.
It is utilized to delay messages sending to a specific time in the future. Message enqueuing
time does not mean that the message will be sent at the same time. It will get enqueued,
but the actual sending time depends on the queue's workload and its state.</p>
</td>
</tr><tr>
	<td class="is-one-third-width-tablet"><a href="https://docs.microsoft.com/en-us/javascript/api/@azure/service-bus/servicebusmessage?view=azure-node-latest#@azure-service-bus-servicebusmessage-sessionid" data-linktype="self-bookmark">session<wbr>Id</a></td>
	<td><p>The session identifier for a session-aware entity. Maximum
length is 128 characters. For session-aware entities, this application-defined value specifies
the session affiliation of the message. Messages with the same session identifier are subject
to summary locking and enable exact in-order processing and demultiplexing. For
session-unaware entities, this value is ignored.
<a href="/en-us/azure/service-bus-messaging/message-sessions" data-linktype="absolute-path">| Message Sessions</a>.</p>
</td>
</tr><tr>
	<td class="is-one-third-width-tablet"><a href="https://docs.microsoft.com/en-us/javascript/api/@azure/service-bus/servicebusmessage?view=azure-node-latest#@azure-service-bus-servicebusmessage-subject" data-linktype="self-bookmark">subject</a></td>
	<td><p>The application specific label. This property enables the
application to indicate the purpose of the message to the receiver in a standardized. fashion,
similar to an email subject line. The mapped AMQP property is "subject".</p>
</td>
</tr><tr>
	<td class="is-one-third-width-tablet"><a href="https://docs.microsoft.com/en-us/javascript/api/@azure/service-bus/servicebusmessage?view=azure-node-latest#@azure-service-bus-servicebusmessage-timetolive" data-linktype="self-bookmark">time<wbr>ToLive</a></td>
	<td><p>The message’s time to live value. This value is the relative
duration after which the message expires, starting from the instant the message has been
accepted and stored by the broker, as captured in <code>enqueuedTimeUtc</code>. When not set explicitly,
the assumed value is the DefaultTimeToLive for the respective queue or topic. A message-level
<code>timeToLive</code> value cannot be longer than the entity's DefaultTimeToLive setting and it is
silently adjusted if it does. See
<a href="/en-us/azure/service-bus-messaging/message-expiration" data-linktype="absolute-path">| Expiration</a>.</p>
</td>
</tr><tr>
	<td class="is-one-third-width-tablet"><a href="https://docs.microsoft.com/en-us/javascript/api/@azure/service-bus/servicebusmessage?view=azure-node-latest#@azure-service-bus-servicebusmessage-to" data-linktype="self-bookmark">to</a></td>
	<td><p>The "to" address. This property is reserved for future use in routing
scenarios and presently ignored by the broker itself. Applications can use this value in
rule-driven <a href="/en-us/azure/service-bus-messaging/service-bus-auto-forwarding" data-linktype="absolute-path">| auto-forward chaining</a>
scenarios to indicate the intended logical destination of the message.</p>
</td>
</tr>	</tbody></table>