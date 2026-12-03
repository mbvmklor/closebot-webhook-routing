# CloseBot custom webhook: which of the three do you need, where is it, and why isn't your flow replying? (Blank Source channel, action node, and outbound API, step by step)

"Custom webhook" in CloseBot refers to three unrelated features: an inbound channel that lets another platform's messages reach your bot, an action node that calls an external API mid-conversation, and an outbound configuration you set through the developer API. Pick the wrong one and you land on a screen that has none of the fields the guide you're following told you to fill in.

Below, all three are covered in the order you'd actually build them, with the required fields, the optional fields that quietly change what your bot can do, and the failure points that only surface once real traffic arrives.

## The same phrase, three different screens

| What you're trying to do | Feature to use | Where it lives |
| --- | --- | --- |
| Get messages from another platform into CloseBot and reply back through it | Custom channel | Source list → your blank source → channel list → **Webhook** |
| Call an API at a specific point in a conversation and use the result in later nodes | Custom Webhook action | Inside a job flow, as an action node |
| Register a callback URL or push conversation data out programmatically | Outbound webhook configuration | Developer API, with `sourceId` as a path parameter |

One thing worth knowing before you follow any tutorial on this: CloseBot publishes documentation on more than one domain. The 2024 articles sit on the older docs.closebot.ai, current help articles on docs.closebot.com, and the API reference on developers.closebot.com. When a guide doesn't match what you see in the app, the publication date on the article is usually why.

## What CloseBot costs, if you're still deciding whether to build on it

CloseBot's documentation doesn't tie custom webhooks to a specific plan. What the plans meter is agents, job flows and messages, so the real question is conversation volume and how many flows you need to run.

| Plan | What you get | Price (monthly billing) | Who it fits | Get started |
| --- | --- | --- | --- | --- |
| Free | 1 agent, 100 messages/month, 1 MB library storage | $0 | Testing one flow against live leads | [Start on the free plan](https://closebot.com/plans?fpr=li87) |
| Business | Agent tiers of 1, 3, 10 or unlimited; 500 messages/month included; $0.01–$0.04 per message over the limit | $64/mo | A single business qualifying leads and booking meetings | [Pick a Business tier](https://app.closebot.com/settings?tab=subscription&fpr=li87) |
| Agency | Unlimited agents, white-label, client rebilling, $499 template library included; $0.012 per sent message, rebillable | $397/mo | Agencies running bots across client accounts | [Open the Agency plan](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Two things to confirm at checkout rather than assume. CloseBot's plans page has carried first-year discount promotions (a 50% first-year offer was live in late 2025), so the number you see may be lower than list. And there are no refunds. The free plan and the 7-day trial on paid plans are the evaluation window, which means you should spend them on a real lead source, not a demo.

👉 [See the current CloseBot plans and pricing](https://closebot.com/plans?fpr=li87)

## Scenario 1: getting another platform's messages into CloseBot

A custom channel works for any system that meets two conditions: it posts an event to your endpoint whenever a message is received, and it has an API you can call to send a message back through it. CloseBot's docs name Salesforce, Instantly and Twilio as platforms this has been proven to work with. If your platform only does one of the two, a custom channel won't get you all the way there.

To start, open the source list and click an existing blank source, or create a new one. You'll see a channel list with two options: **Webhook** and the chat widget. Choosing Webhook opens a four-step wizard.

**Step 1, Catch.** Copy the event endpoint and paste it into your external application, configured to send *message received* events to that URL. If the external app lets you customize its outbound event, you can turn on the access token requirement, which improves security: with it enabled, other apps can't post their own events to that endpoint. That's the full scope of what the token does. It isn't a payload signature, so don't treat it as verification of message contents. Then click **Start Listening** and send a test event from the external app.

**Step 2, Message Map.** Point received fields at CloseBot fields. **Contact ID** and the **message body** are required. **Attachments** and **State** are optional. State is worth understanding because it's easy to misread: it's any information you purely want passed back to the external application when CloseBot responds. It's a passthrough container, not something the bot reasons about.

**Step 3, Message Send.** Set up how CloseBot replies, following the external app's API documentation. In most cases this is a POST request to an endpoint carrying the contact ID and the reply message body. Typing **@** in the field pulls up the variables you can insert.

**Step 4, Contact Map (optional).** CloseBot has built-in contact fields and tag filters. To use them with this channel, you have to complete this step, which means telling CloseBot how to make a GET contact request and mapping the returned fields onto CloseBot's default fields.

### The step that gets skipped: source filters

Saving the wizard does not make the channel live in your flows. Go to your job flows and set the source filters so your flow is allowed to reply to the new custom webhook channel. Skip it and messages arrive, map correctly, and nothing ever answers. This is the single most common reason a freshly built channel looks broken.

👉 [Open CloseBot and build your first channel](https://app.closebot.com/a?fpr=li87)

## Scenario 2: calling an external API in the middle of a conversation

The Custom Webhook action pulls external information into a conversation, or pushes an update out, at a specific point in a job flow. It assumes you can read an API's HTTP documentation. Add it as an action node and you get five settings:

- **URL**: the endpoint, with a **+** button for inserting variables
- **Method**: GET, POST or whatever the API specifies
- **Query**: query parameters for the URL
- **Body Data**: JSON or form data, whichever the endpoint expects
- **Headers**: under *Advanced Settings*, which is where authentication tokens usually go

**Wait for Response Before Continuing is on by default.** The bot keeps replying to the visitor while the request is in flight, but the flow itself stays parked on that node until a response comes back. If you don't care about the answer, deselect it. Firing an event to Google Analytics at a certain stage of the conversation is the example CloseBot's docs use.

### The Test Webhook rule that breaks flows later

If you want to use the response in downstream nodes, enter sample values and click **Test Webhook** before saving, and confirm the response is what you expect. The test result has to be visible in the **Response** box at the moment you click save. Come back a week later to adjust the URL or a header without re-running the test, and the variables you were referencing further down the flow are no longer available. Budget a re-test for every edit.

A worked example from CloseBot's documentation shows how the pieces connect. Ask the visitor for their first and last name, then call `https://api.agify.io/` with GET and a `name` query parameter pointed at the contact name. Test it first with a fake name (the docs use "Bryce DeCora") so you get a sample response back, then swap the fake value for the variable and save. Later nodes can reference `count`, `age` and `name`. A branch action routes on the predicted age, a statement node recommends a Facebook group if the contact looks under 40, and a conversation action picks the Q&A back up.

## Scenario 3: outbound configuration and custom tools

The programmatic route is the developer API endpoint **Save the outbound webhook configuration**. It authorizes with a CloseBot API key, takes `sourceId` as a required path parameter, and accepts a body containing `mode`, `webhookCallbackUri`, `setFieldTemplate` and `externalApiKey`. Treat the API reference as the source of truth for request details on your account rather than copying a payload from a blog post.

Custom tools are a separate case. Some third-party integrations treat a CloseBot custom tool as a webhook target: you paste a webhook URL into the tool, add a bearer token in the Authorization header, and the third party receives a POST each time the tool fires, with the response used in CloseBot's reply. That's the integration vendor's documented setup, not something CloseBot's own documentation prescribes, so follow the vendor's page if you go that route.

## Five ways these setups fail

1. **Channel built, no source filter.** Covered above, and still the most frequent. The channel exists, messages arrive, no flow is allowed to answer.
2. **Contact Map skipped.** Everything works until you want CloseBot's built-in contact fields or tag filters, and then it doesn't, because the mapping step was never completed.
3. **Message Send written as a generic request.** The external API needs a POST carrying the contact ID and the reply body. Anything else and CloseBot receives fine but can't answer.
4. **Webhook action edited without a re-test.** The node saves, the flow runs, and the downstream variables are gone.
5. **Wait for Response left on for a fire-and-forget call.** The flow stalls on the node while the bot keeps chatting, which looks like a timing bug and isn't.

## The old channel override trick

An older CloseBot article, published in 2024 on the previous docs domain, describes adding a `channel` parameter under Custom Data on the CloseBot webhook to force the reply onto a different channel. The listed values were **SMS** (text), **Live_Chat** (GoHighLevel chat widget), **FB** and **IG**, and the typical use case was switching a conversation to SMS once the contact's phone number had been collected. That article predates custom channels and its channel list doesn't include them, so read it as a legacy technique rather than a current capability list. The 2026 documentation for custom channels doesn't mention the parameter at all.

## FAQ

**Can I run a custom webhook channel alongside CloseBot's native channels?** A blank source is CloseBot's route for using the product standalone, and its channel list currently offers the webhook channel and the embedded chat widget. Native channels are configured elsewhere. Within a blank source you're not choosing one channel type over another.

**Do I need to write code?** You need to be comfortable with HTTP requests: method, query parameters, JSON or form bodies, headers. The channel wizard also requires you to read the external platform's API docs to know what a reply request should look like.

**Can I do a one-way push only?** Yes, with the Custom Webhook action and Wait for Response deselected. That's the right tool when you're sending an event out and don't need anything back.

**My test event never arrives. What do I check first?** Whether the event endpoint was pasted exactly, whether the external app is configured to send *message received* events, whether an access token requirement was enabled that the sender isn't satisfying, and whether **Start Listening** was actually clicked.

**Which plan do I need for custom webhooks?** CloseBot doesn't document a plan restriction. The plans meter agents, job flows and messages, so size against your conversation volume and check the current plan terms before you commit.

## Picking your route

If another platform can post message events and send replies through an API, build the custom channel and don't forget the source filters. If you need outside data mid-conversation, or a single push with no return value, use the Custom Webhook action and re-test every time you touch it. If you're wiring things up programmatically or through a third-party tool, go to the developer API or the vendor's own setup page.

Before you pay, check two things on the plans page: the price you'll actually be charged, since CloseBot has run first-year promotions, and the fact that there are no refunds, which makes the free plan and the 7-day trial your real testing window.

👉 [Check the current CloseBot plans before you build](https://closebot.com/plans?fpr=li87)
