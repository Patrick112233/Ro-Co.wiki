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
* Development speed is okay since Bootspring comes with predefined Templetes and Themes
* Security the provided technology stack is client only however, react comes with a bunch of apis to support JWT handling
* React and Javascript by default support RestCalls


### Rejected alternatives:
**spring boot vaadin:** An server side frontend implementation of springboot. <br/>
Cons:
* Overly complicated API
* Bad documentation
* Small community
* No split bitween backend and frontend

Pros:
* Serverside validation
* Security (Less knolede for attacker)


## Status
Accepted

## Consequences
* Client Side Rendering -> No server for the frontend.
* Validation at Front and backend is reqired.

