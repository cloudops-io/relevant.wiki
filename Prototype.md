# Prototype

- Can create new wiki (keep in mind hierarchy of wikis / users / orgs)
- Use a wysiwyg editor in browser to modify markdown

## Workflow (Web)
1. Browse to page (static HTML from cloudfront)
2. Poll for edit lock
3. Click edit
  - Lock page for edit
  - Make changes
4. Hit save
  - Sends saveObject
     - Name (of file, end of URL)
     - Format (markdown) 
     - Body of file
     - Commit message
5. saveObject --> /save/${wiki-identifier}
  - if new file
     - Create file, with body contents
  - Commit file with commit message
  - Push commit
  - Generate static html for page
  - Update cloudfront cache
  - Release lock
  

 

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