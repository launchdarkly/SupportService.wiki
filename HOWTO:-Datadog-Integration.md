LaunchDarkly has two integrations with Datadog. The first is the one you'll see the most documentation for, the [Relay proxy integration](https://docs.datadoghq.com/integrations/launchdarkly/). However, this integration is only mildly useful for demoing as it only applies to customers who will be using the Relay proxy.

The second integration is the new one that's currently in beta. [This new integration](https://docs.launchdarkly.com/docs/datadog) sends audit events directly to [Datadog's events API](https://docs.datadoghq.com/api/?lang=python#events). Datadog's [event stream](https://docs.datadoghq.com/graphing/event_stream/) captures events from your infrastructure and allows you to overlay those events in context with any timeseries metrics. This is extremely useful for giving context to events that might occur in a customer's infrastructure or service. For example, if you see a spike in usage on your service, this integration will give you insight into whether a flag change event might have occurred right before that spike -- making it much easier to reason about the spike itself.

## Configuring the integration

This new integration is fairly trivial to configure. The only prerequisites are that you have access to a Datadog account as an admin. If you don't you can [signup for a trial account](https://www.datadoghq.com).

Once you have access to a Datadog account, you'll just need to [grab an API key](https://app.datadoghq.com/account/settings#api) from the Integrations > API page.

