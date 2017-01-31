Some remarks about the new podcastparser.

=== XML Namespaces ===

==== Currently-supported namespaces (at least partially) ====

* '''http://www.itunes.com/dtds/podcast-1.0.dtd'''
** iTunes Podcasting
* '''http://www.w3.org/2005/Atom/'''
** Atom Syndication Format
* '''http://search.yahoo.com/mrss/'''
** Media RSS

==== Possibly supported in future versions ====

=====Chapter Marks=====
* '''http://podlove.org/simple-chapters'''
** Chapter information
* '''http://www.rawvoice.com/rawvoiceRssModule/'''
** Rating, Frequency, Poster, WebM, MP4, Metamark (kind of chapter-like markers)
* '''http://emonk.net/IGOR'''
** IGOR Chapter Marks

=====Others=====
* '''http://libsyn.com/rss-extension'''
** contactPhone, contactEmail, contactTwitter, contactWebsite, wallpaper, pdf, background
* '''http://www.wellformedweb.org/CommentAPI/'''
** Comments to a given item (readable via RSS)
* '''http://webns.net/mvcb/'''
** Error Reports To Field (usually a mailto: link)
* '''http://web.resource.org/rss/1.0/modules/syndication/'''
** Update period, frequency and base (for skipping updates)
* '''http://backend.userland.com/creativeCommonsRssModule'''
** Creative commons license for the content
* '''http://web.resource.org/rss/1.0/modules/content/'''
** Actual content of websites, in multiple format (description replacement/alternative)
* '''http://www.pheedo.com/namespace/pheedo'''
** Original link to website and original link to enclosure (without going through pheedo redirect)
* '''http://www.w3.org/2003/01/geo/wgs84_pos#'''
** Geo-Coordinates per item
* '''http://conversationsnetwork.org/rssNamespace-1.0/'''
** Intro duration in milliseconds (for skipping the intro), ratings
* '''http://purl.org/dc/elements/1.1/'''
** dc:creator (author / creator of the podcast, possibly with e-mail address)
* '''http://www.tristana.org'''
** tristana:self (canonical URL to feed)
* '''http://blip.tv/dtd/blip/1.0'''
** Show name, show page, picture, username, language, rating, thumbnail_src, license
