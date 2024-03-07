# Notes of Weekly Meetings (Thursday 15:00 CET)

We have regular meetings where we talk about our work on and with ActivityPods. Feel free to join, if you are curious or have an issue that you would like to talk about!

- 📌 Where? https://bbb.paquerette.eu/b/ass-t8y-gvd-pwg
- :clock1: When ? Every Thursday at 15:00 CET

# ​Notes for 2024-03-07

## LDP Registry

Goal is to dereference the public key in the WebId, because Laurin is working on key management (for LD signature and Z-Cap).

- LDP registry code: https://github.com/assemblee-virtuelle/semapps/blob/next/src/middleware/packages/ldp/services/registry/index.
- There is a ControlledContainerMixin (https://semapps.org/docs/middleware/ldp/controlled-container), but the WebID is not using it. So he wants to refactor it to use it.
- WebID is used for Pods and non-Pods configuration. It's probably better not to "fix"
- LDP Registry needs to be better documented (on SemApps website or in-line comments)

## Self-hosting

People are worried about having to choose a Pod provider, and would prefer to have their own self-hosted Pod Provider (with only their account).

- This is something we plan to offer
- Mastodon offer an installation for one-account instances
- Damon will create an issue about this subject.

## Mastopod presentation by Sébastien

https://github.com/assemblee-virtuelle/mastopod

- Took around 3 working days to code until now
- Uses client-to-server API and supports foreign account infinite scrolling (in comparison to Mastodon). We think we are the only one to do that ! Required to pass through our proxy to solve CORS problems, and also because some Mastodon servers are running in "protected" mode, which require HTTP signature to fetch objects.
- We fixed Mastodon-compatibility problems https://github.com/assemblee-virtuelle/semapps/pull/1238
- We improved `useCollection` hook to handle infinite loader. Loading inbox, outbox or followers/following lists is now very easy, thanks to react-query. https://github.com/assemblee-virtuelle/semapps/pull/1237

## Presentation of Memory by Damon

- Focus on UX
- Selection of communities
- Use Signal protocol for encryption
  - Side Note: There's a new article from Inrupt team about Solid & E2EE: https://www.inrupt.com/blog/solid-e2e
- More questions maybe next week!

## NLnet
Call between Sébastien and employee at NLnet.
- Funding Requirements: Mostly, they can't fund pure maintenance work, in contrast to what the name suggests.
- They talked about the worries of where Solid is going and that it hasn't gained wide-spread adoption. Doubts were also expressed, if ActivityPub is going to make the race and attract majorities (over ATProto for example). But since APods is very modular, it should be possible to change protocols if the time requires to or to use bridges

## My Data tab

- Sébastien is going to implement a new tab on the ActivityPods frontend app that can let users browse the data in their pods.