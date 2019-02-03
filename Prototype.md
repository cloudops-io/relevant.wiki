# Prototype

- Can create new wiki (keep in mind hierarchy of wikis / users / orgs)
- Use a wysiwyg editor in browser to modify markdown

## Workflow (Web)
1. Browse to page (static HTML from cloudfront)
2. Click edit
  - Get lock on page
  - Make changes
3. Hit save
  - Sends markdown 

 

## Frontend Design

## Backend Design


## Git?
**Benefits**
- Metadata: character level edit tracking
- Plain text editing: can check out repo and just make offline changes and merge up
- Scalable backend: just code commit repos

**Cons**
- Can you mess up the central services by radical changes to local checkout
- client side js-git, security?
- support collaboration

## Git Notes
- Might prioritize web workflow, and make offline / local users deal with merge conflicts themselves.
- Me too!
- Testing!