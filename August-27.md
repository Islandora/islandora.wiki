Zoom Link: https://zoom.us/j/968367412

# Attending

- Rosie Le Faive
- Seth Shaw
- Don Richards
- Bethany Seeger

# Agenda

## Old Business / New Business

- Branches in Islandora

## Notes

### General question about how to run meetings, organizationally
### Branches in Islandora

- What modules do we consider islandora 
 - https://docs.lefaive.ca/w/index.php/Repository_Diagram
 - https://docs.google.com/spreadsheets/d/1rC9EVXIxZQIUxGgquCytlDFUoZgCnow0uuxfBiRGC5s/edit#gid=0
- Drupal has things like 2.0-dev and 3.0-dev
 - github branches named 2.x, 3.x
 - composer would use dev-2.x for development and 2.0.0 for release
 - https://github.com/composer/composer/blob/master/doc/articles/versions.md
- We could have a 2.x-dev and apply tags as we have releases
- We have some tests, just not for everything.
- Don is working on BeHat stuff for ISLE now.
- Should we ask committers to start adding tests when they add fixes/features to Islandora things
  - tricky balance between getting in material and having good test coverage
  - at least having a test suite to run against (consisting of existing tests) that must pass before a PR is accepted
- Composer 2 and moving to it