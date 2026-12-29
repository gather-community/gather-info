#### What technologies and programming languages is Gather made with?

We have chosen a very well established technology stack to ensure Gather's longevity:

* Web: Ruby on Rails
* Database: PostgreSQL
* Search: Elasticsearch
* Frontend: Stimulus, Bootstrap, Tailwind
* Data Viz: D3

#### Can we get our data out of Gather for analysis or if we want to go elsewhere?

Yes.

Gather offers CSV export of member data, meals, meal signups, billing accounts, and transactions. CSV is great for doing data analysis, importing to other tools, etc.

However, we recognize that CSV outputs are not complete archives of your data. For this reason, we also pledge to provide full SQL and filesystem dumps of your community's data upon request.

We do not believe in data lock-in!

#### Does Gather have an API?

Not yet. What would you need one for? [Let's talk](/contact).

#### What about calendars? Email? File storage? Other features?

See the [planned feature roadmap](/roadmap) for what we have in store. If your idea isn't there, [let us know](/contact).

#### Where is our data?

Our data is stored at Digital Ocean, whose servers are in New York.

#### What about privacy? Is our data shared with other communities using Gather?

No. All the communities are strictly separated within the application. All data is transmitted over an encrypted connection. The most sensitive fields, such as medical information, allergies, and emergency contact phone numbers, are also encrypted in the database. The servers themselves are locked down according to industry standard practices.

#### Can we self-host our own Gather instance?

Gather is [open source](https://github.com/gather-community/gather) so anyone is free to setup their own instance.

Self-hosting is also not likely to be a cost-saving measure once you consider the value of your members' time. Maintaining an active, complex web application takes a lot of time and expertise.

Self-hosting could be a sensible model if you have a lot of developer talent (and time) in your community and you want to do a lot customization. In that case, it would be great to work together to keep as much of that code as possible in the mainline and available for other communities to benefit from.

We like to think that contributing to Gather (either with code or with dollars) is an investment in a movement.

#### What about system backups?

The full system is backed up nightly in the cloud.

#### What kind of security does Gather utilize?

Gather is a security-first application. We used popular, battle-tested frameworks, specifically Ruby on Rails, Devise, and Pundit, to build Gather. We also have extensive automated tests to prevent bugs or regressions as we continue to work on the system. All Gather traffic goes over a secure HTTPS connection. Email addresses must be confirmed to prevent account hijacking. We enforce intelligent password strength rules. The list goes on.
