This wiki page is a follow up of a discussion [@lukaszklis](/lukaszklis) and [@jonicious](/jonicious) we had on November's CSSclasses. Feel free to discuss anything we've listed below.

## "Organization's" website

Follow the same approach as CSSconf does on <http://cssconf.org>: mention what CSSclasses is about, how to run one, links to already existing "editions", list of all the upcoming events.

The page should contain the following:
- What CSSclasses is about
- Code of Conduct
- How to run a workshop
- List of all upcoming events

## City-specfic website

Have one website per city, could use the subdomains (i.e. berlin.cssclass.es, hamburg.cssclass.es, etc.) to have information about the local organisers, list of the upcoming events, and how to contribute to the local edition of workshops.

Simplify the "About" page to mention only the basics, what the event is about, and who's a part of the team organising events in the specific city.

## "Bootstrap" website

Have a GitHub repository with a "bootstrap"/skeleton website for the cities, which can be forked and easily adjusted via `_config.yml` to quickly set up the site (there is a possibility of an e-mail account with `@cssclass.es` domain).

## Materials

Extract them to a separate repo, which would use a subdomain (i.e. material.cssclass.es) which would use a similar documentation-alike layout (i.e. <https://facebook.github.io/react/docs/state-and-lifecycle.html>).

Learning materials are a joint effort of the entire community, thus it would make sense to have it shared and maintained between different cities.

Having an "Edit on GitHub" button (like React does) could be handy.

## Translations

Would be nice to finally have translations available for the websites, and for the learning materials (we could try out the jekyll-polyglot plugin for Jekyll).

## Branding

We should re-use the already existing branding with small adjustments for the new elements and whatnot.