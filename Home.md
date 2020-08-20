Welcome to the LifeTracker Wiki!

# Undocumented things that should be documented
Whatever the heck is going on with the flask_login user_loader function. It can't be in the models.py file, because it needs to import the contextual session from crud.py, which imports base from the models.py file, which causes a circular import. So it should be in its own file (or in the flask_app/__init__.py or something, which is _clearly_ wrong), but then it never gets run because before it was only getting run because UserApp was being imported from models.py so the rest of models.py got run as a side effect. This also seems clearly wrong, but splitting into its own file means I have to make sure it gets run somehow, so I import its module in its sub-package's __init__.py.

Installing Selenium? Maybe mostly self-explanatory except that I'm using chrome and chrome's third party webdriver. Does/should that matter for tests? Also maybe I should add firefox...

~~Why I'm using a context manager instesad of sqlalchemy's `scoped_session()` function. (https://stackoverflow.com/a/12223711)~~ Why I'm using sqlalchemy's `scoped_session` function instead of a context manager. :/

# Additional Documentation
## Developer Guides and Resources
* [[Installation|Installation For Local Development]]
* [[Project Architecture/Design|Project Design]]
* [[Database Documentation|Database Documentation]]
* [[Google Forms Integration|Google Forms Integration]]
* [[Useful Commands|Useful Commands]]
* [[Miscellaneous Domain Knowledge|Misc]]