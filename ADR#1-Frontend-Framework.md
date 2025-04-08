# ADR#1: Frontend Framework
It's about deciding the used frontende technology stack. 
The desition should consider <br/>
* Development speed (it should be easy and fast to develope frontend)
* Documentation and community Support
* Implementaion with RestAPI 
* Security and JWT-autentication
* Adaptability

## Decision
Desition Overview: We will use React(JavaScript), Bootstrap, HTML to write an web frontend.
 
## Rationale 
* React has a large community and is used frequently on varios big web platforms
* React has a good documentation [react api](https://react.dev/reference/react)
* Development speed is good since Bootspring comes with predefined Templetes and Themes
* Security the provided technology stack is client only however, react comes with a bunch of apis to support JWT handling
* React and Javascript by default support RestCalls


### rejected alternatives:
**spring boot vaadin:** An server side frontend implementation of springboot. <br/>
Cons:
* Overly complicated API
* Bad documentation
* Small community
* No split bitween backend and frontend

Pros:
* Serverside validation
* Security (Less knolede for attacker)




Describe here the rationale for the design decision. Also indicate the rationale for significant *rejected* alternatives. This section may also indicate assumptions, constraints, requirements, and results of evaluations and experiments.

## Status
[Proposed | Accepted | Deprecated | Superseded]
If deprecated, indicate why. If superseded, include a link to the new ADR. 

## Consequences
Describe here the resulting context, after applying the decision. All consequences should be listed, not just the "positive" ones. 