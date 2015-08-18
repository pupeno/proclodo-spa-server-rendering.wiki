Things to check out:

* https://github.com/DomKM/omelette
* https://github.com/pandeiro/agua

Relevant:

[23:03] pupeno: Today at the London Project Clojure Dojo we were trying to figure how to do server side rendering of a SPA and we arrived at your omelette which we successfully run on our own machines.

[23:04] pupeno: domkm: we found out how you are doing the server-side rendering but when we tried to apply it we got an error about document not being defined, from the javascript engine. I was wondering, before I go in a witch hunt, if this rings any bell? Our generated JS is quite different to your JS.

[23:06] domkm: pupeno: `document` is not defined in Nashorn. neither is `window` or many of the objects in a browser JS environment.

[23:06] pupeno: domkm: how do you work around that in omelette?

[23:08] pandeiro: @pupeno: not omelette but i've worked around that issue -- there's an example here: https://github.com/pandeiro/agua

GitHub
pandeiro/agua
agua - Utilities for writing simple webapps

[23:08] pandeiro: (in the README)

[23:08] domkm: pupeno: Leave all the rendering and DOM stuff to React. Try not to do any of it manually. When you have to access browser APIs, put that logic in lifecycle methods that only run in the browser, like `componentDidMount`.

[23:11] pupeno: domkm: mh, ok, I’ll look into that.

[23:11] pupeno: pandeiro: how did you workaround it?

[23:11] domkm: pupeno: Let me know how it goes. :simple_smile: