# The Anatomy of a Webserver


## What do we mean when we say "webserver"?

Before we go any further, we should take the opportunity to do a little bit of disambiguation.
When we speak of webservers, we may be refererring to two _different, but very closely_ things. They are the following:
1. **web server**: this a computer (often a very high-powered, server-grade computer) which is equipped and optimized to
store, process, and deliver requested web pages and applications to users over the internet. To equip a computer with this
ability, we use the second form of a webserver, which is the
2. **webserver software**: this is some software that enables a computer to listen to, understand, and formulate
responses over HTTP communication (the language of the internet). When we want to work on a project that will allow us to
interact with things over the internet (via a browser, mobile app, or internet of things), this is the software which will
enable us to make the computers talk to one another.

Now that we covered the two possible meanings of a webserver, it should be noted that from here on out, when we use the
term "webserver" we will be focusing on the second meaning of the word, which is the _webserver software_. Don't fret, we
will be sure to cover the first topic (the computer and it's components) in a future lesson!

## A Goofy Analogy

Imagine it's Christmas time. You've just sat down, cozy in your ugly sweater with a glass of egg nog, ready to write a
letter to Santa containing a list of all the things you deserve for your good behaviour all year. Well, you know exactly
what you want, and in no time at all, you stuff your seven-page list of demands in an envelope, address it to the North Pole,
and drop in the mailbox. From there, the ever-diligent postal system does what it does best and delivers the letter to
Santa's workshop.

_Side note: In this analogy, the postal system would be "the Internet" (TCP/IP; transport layer), but we will discuss
that in more detail in a future lesson._

At Santa's workshop, we meet a bright little elf in the mailroom; let's call him... Tippy TwinkleToe. Tippy opens your
letter, determines what the letter is about, who it's from, and what's in the list of presents you asked for, and figures out how to
gather those presents. Some toys will be ready, waiting on the shelf, and some of them will need to be custom made for you.
So, he writes a list of instructions for his fellow elves to go and get (or make) all the presents. Some time
later, when all the toys are ready, he goes and wraps each of the items in gift wrap and places them in Santa's sack to
make its way to you on Christmas Eve. 

Now, we can break down all that activity into individual components and liken them to the activity of searching for something
on a browser:

**SPOILER ALERT: Tippy is not really an elf. He is a _webserver_.**

| Christmas Letter Analogy | Actual Internet Activity |
| ------------- |---------------|
| You write a letter to Santa asking for some presents | You type a url in the search bar (ie. 'www.santasworkshop.np/wishlist/AwesomeKid?item1=iPhone&item2=hotWheels') and press Enter, which sends an HTTP GET request |
| Tippy opens the letter | The 'www' webserver for 'santasworkshop.np' accepts HTTP GET request; Tippy is the 'www' webserver |
| Tippy determines what the ltter is about | The webserver has a router for 'wishlist', which is a special function written to process christmas wishes | 
| Tippy figures out who its from | The 'wishlist' router reads the url to get the bit of text after 'wishlist' to figure out the user. In this case, its 'AwesomeKid' |
| Tippy reads the list of wishes | The 'wishlist' router parses the query parameters. In this case, it's {item1: iPhone, item2: hotWheels} |
| Some toys are already made | The webserver will have static assets like pictures, videos, pre-written html which never change. They will be retrieved from the database |
| Some toys will have to be custom made | The webserver will perform some business logic and create custom content specifically for AwesomeKid |
| Tippy gift wraps all the presents | The webserver constructs a HTTP response using all the content the router has gathered (e.g, an HTML page, or a JSON object) |
| The gifts are placed in Santa's sack, and delivered to your house | The HTTP response is sent via the internet's transport layer to your browser |


# Notes
* What is a webserver
* Analogy of a webserver
* Components of a URL
* Functions of a webserver
	* Parse the request
	* trigger action
	* form a resonse
* Examples of webservers
* Fun facts