
################
3 Fetching logic
################

The functionality explained in this section is mostly implemented in the source code file `Fetcher.java <../blob/master/core/src/main/java/org/edamontology/pubfetcher/core/fetching/Fetcher.java>`_.

*****************
Low-level methods
*****************

Getting a HTML document
=======================

Fetching HTML (or XML) resources for both `publications <output#publications>`_ and `webpages <output#webpages>`_/`docs <output#docs>`_ is done in the same method, where either the `jsoup <https://jsoup.org/>`_ or `HtmlUnit <http://htmlunit.sourceforge.net/>`_ libraries are used for getting the document. The HtmlUnit library has the advantage of supporting JavaScript, which needs to be executed to get the proper output for many sites, and it also works for some sites with problematic SSL certificates. As a disadvantage, it is a lot slower than jsoup, which is why using jsoup is the default and HtmlUnit is used only if JavaScript support is requested (or switched to automatically in case of some SSL exceptions).

Supplied `Fetching <cli#fetching>`_ parameters `timeout <cli#timeout>`_ and `userAgent <cli#useragent>`_ are used for setting the connect timeout and the read timeout and the User-Agent HTTP header of connections. If getting the HTML document for a publication is successful and a list of already fetched links is supplied, then the current URL will be added to that list so that it is not tried again for the current publication. The successfully fetched document is returned to the caller for further processing.

A number of exceptions can occur, in which case getting the HTML document has failed and the following is done:

MalformedURLException
  The protocol is not HTTP or HTTPS or the URL is malformed. Getting the URL is tried again as a PDF document, as a few of these exception are caused by URLs that point to PDFs accessible through the FTP protocol.
HttpStatusException or FailingHttpStatusCodeException
  The `fetchException <output#fetchexception>`_ of the publication, webpage or doc is set to ``true`` in case the HTTP status code in the response is ``503 Service Unavailable``. Setting `fetchException <output#fetchexception>`_ to ``true`` means the URL can be tried again in the future (depending on `retryCounter <output#retrycounter>`_ or `fetchExceptionCooldown <cli#fetchexceptioncooldown>`_) as the ``503`` code is usually a temporary condition. Additionally, in case of publications, `fetchException <output#fetchexception>`_ is set to ``true`` for all failing HTTP status codes if the URL is not from "doi.org" and it is not a URL pointing to a PDF, PS or GZIP file.
ConnectException or NoRouteToHostException
  An error occurred while attempting to connect a socket to a remote address and port. Set `fetchException <output#fetchexception>`_ to ``true``.
UnsupportedMimeTypeException
  The response MIME type is not supported. If the MIME type is determined to be a PDF type, then getting the URL is tried again, but as a PDF document.
SocketTimeoutException
  A timeout has occurred on a socket read or accept. A new attempt is made right away and if that also fails with a timeout, then `fetchException <output#fetchexception>`_ is set to ``true``.
SSLHandshakeException or SSLProtocolException
  Problem with SSL. If fetching was attempted with jsoup, then it is attempted once more, but with HtmlUnit.
IOException
  A connection or read error occurred, just issue a warning to the log.
Exception
  Some other checked exception has occurred, set `fetchException <output#fetchexception>`_ to ``true``.

The HTML document fetching method can be tested with the `CLI commands <cli#print-a-web-page>`_ ``--fetch-document`` or ``--fetch-document-javascript`` (but without publications, webpages, docs and PDF support).

Getting a PDF document
======================

Analogous to `getting a HTML document`_. The `Apache PDFBox <https://pdfbox.apache.org/>`_ library is used for extracting content and metadata from the PDF. The method for getting a PDF document is called upon if the URL is known in advance to point to a PDF file or if this fact is found out during the fetching of the URL as a HTML document.

Nothing is returned to the caller, as the supplied `publication <output#content-of-publications>`_, `webpage <output#content-of-webpages>`_ or `doc <output#content-of-docs>`_ is filled directly. For webpages and docs, all the text extracted from the PDF is set as their content, and if a title is found among the PDF metadata, it is set as their title. For publications, the text extracted from the PDF is set to be the fulltext_. Also, title_, keywords_ or theAbstract_ are filled with content found among the PDF metadata, but as this happens very rarely, fetching of the PDF is not done at all if the fulltext_ is already `final <output#final>`_.

Selecting from the returned HTML document
=========================================

The fetched HTML is parsed to a jsoup `Document <https://jsoup.org/apidocs/org/jsoup/nodes/Document.html>`_ and returned to the caller.

Then, parts of the document can be selected to fill the corresponding fields of `publications <output#publications>`_, `webpages <output#webpages>`_ and `docs <output#docs>`_ using the jsoup CSS-like element `Selector <https://jsoup.org/apidocs/org/jsoup/select/Selector.html>`_. This is explained in more detail in the `Scraping rules <scraping>`_ section.

Testing fetching of HTML (and PDF) documents and selecting from them can be done with the `CLI operation <cli#print-a-web-page>`_ ``--fetch-webpage-selector``.

Multithreaded fetching
======================

Only one thread should be filling one publication or one webpage or one doc. But many threads can be filling different `publications <output#publications>`_, `webpages <output#webpages>`_ and `docs <output#docs>`_ in parallel. If many of these threads depend on the same resources, then what can happen is many parallel connections to the same host. To avoid such hammering, locking is implemented around each connection such that only one connection to one host is allowed at once (comparison of hosts is done case-insensitively and "www." is removed). Other threads wanting to connect to the same host will have to wait until the resource is free again.

*********************
Fetching publications
*********************

Resources
=========

Unfortunately, all content pertaining to a `publication <output#content-of-publications>`_ is not available from one sole Internet resource. Therefore, a number of resources are consulted and the final publication might contain content from different resources, for example an abstract from one place and the full text from another.

What follows is a list of these resources. They are defined in the order they are tried: if after fetching a given resource all required `publication parts`_ become `final <output#final>`_, or none of the subsequent resources can fill the missing parts, then the resources below the given resource are not fetched from.

But, if after going through all the resources below (as necessary) more IDs about the publication are known than before consulting the resources, then another run through all the resources is done, starting from the first (as knowing a new ID might enable us to query a resource that couldn't be queried before). In doing this we are keeping track of resources that have successfully been fetched to not fetch these a second time and of course, for each resource, we are still evaluating if the resource can provide us with anything useful before fetching is attempted.

Sometimes, publication IDs can change, e.g., when we find from a resource with better type (see `Publication types`_) that the DOI of the publication is different than what we currently have. In such cases all publication content (except IDs) is emptied and fetching restarted from scratch.

Europe PMC
----------

`Europe PubMed Central <https://europepmc.org/>`_ is a repository containing, among other things, abstracts, full text and preprints of biomedical and life sciences articles. It is the primary resource used by PubFetcher and a majority of content can be obtained from there.

The endpoint of the API is https://www.ebi.ac.uk/europepmc/webservices/rest/search, documentation is at https://europepmc.org/RestfulWebService. The API accepts any of the publication IDs: either a PMID_, a PMCID_ or a DOI_. With parameter `europepmcEmail <cli#europepmcemail>`_ an e-mail address can be supplied to the API.

We can possibly get all `publication parts`_ from the Europe PMC API, except for fulltext_, efo_ and go_ for which we get a ``Y`` or ``N`` indicating if the corresponding part is available at the `Europe PMC fulltext`_ or `Europe PMC mined`_ resource. In addition, we can possibly get values for the publication fields `oa <output#oa>`_, `journalTitle <output#journaltitle>`_, `pubDate <output#pubdate>`_ and `citationsCount <output#citationscount>`_. Europe PMC is currently the only resource we can get the `citationsCount <output#citationscount>`_ value from.

Europe PMC itself has content from multiple sources (see https://europepmc.org/Help#whatserachingEPMC) and in some cases multiple results are returned for a query (each from a different source). In that case the MED (MEDLINE) source is preferred, then PMC (PubMed Central), then PPR (preprints) and then whichever source is first in the list of results.

Europe PMC fulltext
-------------------

Full text from the `Europe PMC`_ API is obtained from a separate endpoint: https://www.ebi.ac.uk/europepmc/webservices/rest/{PMCID}/fullTextXML. The PMCID_ of the publication must be known to query the API.

The API is primarily meant for getting the fulltext_, but it can also be used to get the parts pmid_, pmcid_, doi_, title_, keywords_, theAbstract_ if these were requested and are still non-`final <output#final>`_ (for some reason not obtained from the main resource of `Europe PMC`_). In addition, `journalTitle <output#journaltitle>`_ and `correspAuthor <output#correspauthor>`_ can be obtained.

Europe PMC mined
----------------

Europe PMC has text-mined terms from publication full texts. Such EFO terms can be obtained from https://www.ebi.ac.uk/europepmc/webservices/rest/PMC/{PMCID}/textMinedTerms/EFO or https://www.ebi.ac.uk/europepmc/webservices/rest/MED/{PMID}/textMinedTerms/EFO and GO terms can be obtained from the same URLs where "EFO" is replaced with "GO_TERM". These resources are the only way to fill the `publication parts`_ efo_ and go_ and only those publication parts can be obtained from these resources. Either a PMID_ or a PMCID_ is required to query these resources.

PubMed XML
----------

The `PubMed <https://www.ncbi.nlm.nih.gov/pubmed/>`_ resource is used to access abstracts of biomedical and life sciences literature from the MEDLINE database.

The following URL is used for retrieving data in XML format for an article: https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?retmode=xml&db=pubmed&id={PMID}. As seen, a PMID_ is required to query the resource. Documentation is at https://www.ncbi.nlm.nih.gov/books/NBK25500/.

In addition to theAbstract_, the `publication parts`_ pmid_, pmcid_, doi_, title_ and mesh_ can possibly be obtained from PubMed. Also, the publication part keywords_ can seldom be obtained, but if keywords_ is the only still missing publication part, then the resource is not fetched (instead, `PubMed Central`_ is relied upon for keywords_). In addition, we can possibly get values for the publication fields `journalTitle <output#journaltitle>`_ and `pubDate <output#pubdate>`_.

PubMed HTML
-----------

Information from PubMed can be ouput in different formats, including in HTML (to be viewed in the browser) from the URL: https://www.ncbi.nlm.nih.gov/pubmed/?term={PMID}. By scraping the resultant page we can get the same `publication parts`_ as from the XML obtained through PubMed E-utilities, however the HTML version of PubMed is only fetched if by that point title_ or theAbstract_ are still non-`final <output#final>`_ (i.e., `PubMed XML`_, but also `Europe PMC`_, failed to fetch these for some reason). So this is more of a redundant resource, that is rarely used and even more rarely useful.

PubMed Central
--------------

`PubMed Central <https://www.ncbi.nlm.nih.gov/pmc/>`_ contains full text articles, which can be obtained in XML format from the URL: https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?retmode=xml&db=pmc&id={PMCID}, where {PMCID} is the PMCID_ of the publication with the "PMC" prefix removed.

It is analogous to `Europe PMC fulltext`_ and used as a backup to that resource for getting content for articles available in the PMC system.

DOI resource
------------

Sometimes, some `publication parts`_ must be fetched directly from the publisher. A DOI_ (Digital Object Identifier) of a publication is a persistent identifier which, when resolved, should point to the correct URL of the journal article.

First, the DOI is resolved to the URL it redirects to and this URL is fed to the `Getting a HTML document`_ method. If the URL has a match in the JavaScript section of the `Journals YAML <scraping#journals-yaml>`_ scraping configuration, then the HTML document will be fetched using JavaScript support. The publication parts that can possibly be scraped from the article's page are doi_, title_, keywords_, theAbstract_, fulltext_ and possibly (but very rarely) pmid_ and pmcid_. These publication parts are extracted from the web page using corresponding `scraping rules <scraping>`_. If no `scraping rules <scraping>`_ are found, then the content of the HTML ``<title>`` element will be set as the value of the publication part title_ (if title_ is still non-`final <output#final>`_) and the whole text of the HTML set as the value of fulltext_ (if fulltext_ is still non-`final <output#final>`_). Additionally, a link to the web page containing the full text of the article and a link pointing to the article PDF might be added to `Links`_, if specified by the `scraping rules <scraping>`_.

In contrast to the other resources, ``<meta>`` elements are looked for in the HTML as these might contain the publication parts pmid_, pmcid_, doi_, title_, keywords_ and also theAbstract_, plus `Links`_ to additional web pages or PDFs containing the article. More about these meta tags is described in `Meta`_.

Also, in contrast to other resources, the final URL resolved from the DOI is added to `visitedSites <output#visitedsites>`_.

Unpaywall
---------

The Unpaywall service helps to find Open Access content. It us mainly useful for finding PDFs for some articles for which no full text content was found using the above resources, but it can help in filling a few other `publication parts`_ and fields also, such as `oa <output#oa>`_. The service was recently called oaDOI.

The API is queried as follows: https://api.unpaywall.org/v2/{DOI}?email={`oadoiEmail <cli#oadoiemail>`_}, documentation is at https://unpaywall.org/products/api. As seen, the DOI_ of the publication must be known to query the service.

The response will be in JSON format, which is why the method of `Getting a HTML document`_ is not used (but the process of obtaining the resource is analogous). Unpaywall will be called if title_, theAbstract_ of fulltext_ are non-`final <output#final>`_ (or pmid_, pmcid_, doi_ are non-`final <output#final>`_, but only if these are the only publication parts requested). From the response we can possibly directly fill the publication part title_ and the fields `oa <output#oa>`_ and `journalTitle <output#journaltitle>`_. But in addition we can find `Links`_ to web pages containing the article or to PDFs of the article.

Meta
----

The web pages of journal articles can have metadata embedded in the HTML in ``<meta>`` elements. Sometimes this can be used to fill `publication parts`_ which have not been found elsewhere.

There are a few standard meta tag formats, those supported by PubFetcher are: HighWire, EPrints, bepress, Dublin Core, Open Graph, Twitter and generic tag (without any prefix). An example of a HighWire tag: ``<meta name="citation_keyword" content="foo">``. An example of a Open Graph tag: ``<meta property="og:title" content="bar" />``.

Publication parts potentially found in ``<meta>`` elements (depending on format) are: pmid_, pmcid_, doi_, title_, keywords_, theAbstract_. Additionally, `Links`_ to web pages containing the article or to PDFs of the article can be found in some meta tags.

In web pages of articles of some journals the standard ``<meta>`` tags are filled with content that is not entirely correct (for our purposes), so some exceptions to not use these tags for these journals have been defined.

``<meta>`` elements are only searched for in all web pages resolved from DOI and also in all web pages added to `Links`_.

Links
-----

Links to web pages containing an article or to PDFs of the article can be found in the `Unpaywall`_ resource, in some `Meta`_ tags and in web pages (resolved from `DOI`_ or from `Links`_) that have `scraping rules <scraping>`_ specifying how to extract links. In addition to its URL, a publication type (see `Publication types`_) corresponding to the resource the link was found from, the URL of the web page the link was found from and a timestamp, are saved for each link.

These links are collected in a list that will be looked through only after all other resources above have been exhausted. DOI_ links (with host "doi.org" or "dx.doi.org") and links to web pages of articles in the PMC system (either Europe PMC or PubMed Central) are not added to this list. But, in case of PMC links, a missing PMCID_ (or PMID_) of the publication can sometimes be extracted from the URL string itself. In addition, links that have already been tried or links already present in the list are not added to the list a second time.

Links are sorted according to `publication types`_ in the list they are collected to, with links of `final <output#final>`_ type on top. Which means, that once fetching of resources has reached this list of links then links of higher types are visited first. If `publication parts`_ title_, keywords_, theAbstract_ and fulltext_ are `final <output#final>`_ or with types that are better or equal to types of any of the remaining links in the list, then the remaining links are discarded.

In case of links to web pages the content is fetched and the publication is filled the same way as in the `DOI resource`_ (including the addition of the link to `visitedSites <output#visitedsites>`_), except the resolving of the DOI to URL step is not done (the supplied URL of the link is treated the same as a URL resolved from a DOI). In case of links to PDFs the content is fetched and the publication is filled as described in `Getting a PDF document`_.

Publication types
=================

Publication part types are the following, ordered from better to lower type:

europepmc
  Type given to parts got from `Europe PMC`_ and `Europe PMC mined`_ resources
europepmc_xml
  From `Europe PMC fulltext`_ resource
europepmc_html
  Currently disabled
pubmed_xml
  From `PubMed XML`_ resource
pubmed_html
  From `PubMed HTML`_ resource
pmc_xml
  From `PubMed Central`_ resource
pmc_html
  Currently disabled
doi
  From `DOI resource`_ (excluding PDF links)
link
  Link to publication. Not used in PubFetcher itself. Meant as an option in applications extending or using PubFetcher.
link_oadoi
  Given to `Links`_ found in Unpaywall_ resource (excluding PDF links)
citation
  From HighWire Meta_ tags (excluding links)
eprints
  From EPrints Meta_ tags (excluding links)
bepress
  From bepress Meta_ tags (excluding PDF links)
link_citation
  Links_ from Highwire Meta_ tags (excluding PDF links)
link_eprints
  Links_ from EPrints Meta_ tags (excluding PDF links)
dc
  From Dublin Core Meta_ tags
og
  From Open Graph Meta_ tags
twitter
  From Twitter Meta_ tags
meta
  From generic Meta_ tags (excluding links)
link_meta
  Links_ from generic Meta_ tags (excluding PDF links)
external
  Type given to externally supplied pmid_, pmcid_ or doi_
oadoi
  From Unpaywall_ resource (excluding links, currently only title_)
pdf_europepmc
  Currently disabled
pdf_pmc
  Currently disabled
pdf_doi
  Type given to PDF Links_ extracted from a `DOI resource`_ or if the DOI itself resolves to a PDF file (which is fetched as described in `Getting a PDF document`_)
pdf_link
  PDF from link to publication. Not used in PubFetcher itself. Meant as an option in applications extending or using PubFetcher.
pdf_oadoi
  PDF Links_ from Unpaywall_ resource
pdf_citation
  PDF Links_ from HighWire Meta_ tags
pdf_eprints
  PDF Links_ from EPrints Meta_ tags
pdf_bepress
  PDF Links_ from bepress Meta_ tags
pdf_meta
  PDF Links_ from generic Meta_ tags
webpage
  Type given to title_ and fulltext_ set from an article web page with no `Scraping rules`_
na
  Initial type of a publication part

Types "europepmc", "europepmc_xml", "europepmc_html", "pubmed_xml", "pubmed_html", "pmc_xml", "pmc_html", "doi", "link" and "link_oadoi" are final types. Final types are the best type and they are equivalent with each other (meaning that one final type is not better than some other final type and their ordering does not matter).

The type of the publication part being final is a necessary condition for the publication part to be `final <output#final>`_. The other condition is for the publication part to be large enough (as specified by `titleMinLength <cli#titleminlength>`_, `keywordsMinSize <cli#keywordsminsize>`_, `minedTermsMinSize <cli#minedtermsminsize>`_, `abstractMinLength <cli#abstractminlength>`_ or `fulltextMinLength <cli#fulltextminlength>`_ in `Fetching <cli#fetching>`_ parameters). The fulltext_ part has the additional requirement of being better than "webpage" type to be considered `final <output#final>`_.

When filling a publication part then the type of the new content must be better than the type of the old content. Or, if both types are final but the publication part itselt is not yet `final <output#final>`_ (because the content is not large enough), then new content will override old content if new content is larger. Publication parts which are `final <output#final>`_ can't be overwritten. Also, the publication fields (these are not publication parts) `journalTitle <output#journaltitle>`_, `pubDate <output#pubdate>`_ and `correspAuthor <output#correspauthor>`_ can only be set once with non-empty content, after which they can't be overwritten anymore.

Publication parts
=================

`Publication <output#content-of-publications>`_ parts have `content <output#content>`_ and contain the fields `type <output#type>`_, `url <output#url>`_ and `timestamp <output#timestamp>`_ as described in the `JSON output <output#json-output>`_ of the publication part pmid_. The publication fields `oa <output#oa>`_, `journalTitle <output#journaltitle>`_, `pubDate <output#pubdate>`_, etc do not contain extra information besides content and are not publication parts.

The publication parts are as follows:

  .. _pmid:

pmid
  The PubMed ID of the publication. Only articles available in PubMed can have this. Only a valid PMID can be set to the part. The `pmid structure <output#pmid>`_.

  .. _pmcid:
pmcid
  The PubMed Central ID of the publication. Only articles available in PMC can have this. Only a valid PMCID can be set to the part. The `pmcid structure <output#pmcid>`_.

  .. _doi:
doi
  The Digital Object Identifier of the publication. Only a valid DOI can be set to the part. The DOI will be normalised in the process, i.e. any valid prefix (e.g. "https://doi.org/", "doi:") is removed and letters from the 7-bit ASCII set are converted to uppercase. The `doi structure <output#doi>`_.

  .. _title:
title
  The title of the publication.  The `title structure <output#title>`_.

  .. _keywords:
keywords
  Author-assigned keywords of the publication. Often missing or not found. Empty and duplicate keywords are removed. The `keywords structure <output#keywords>`_.

  .. _mesh:
mesh
  `Medical Subject Headings <https://www.nlm.nih.gov/mesh/>`_ terms of the publication. Assigned to articles in PubMed (with some delay after publication). The `mesh structure <output#mesh>`_.

  .. _efo:
efo
  `Experimental factor ontology <https://www.ebi.ac.uk/efo/>`_ terms of the publication. Text-mined by the `Europe PMC <https://europepmc.org/>`_ project from the full text of the article. The `efo structure <output#efo>`_.

  .. _go:
go
  `Gene ontology <http://www.geneontology.org/>`_ terms of the publication. Text-mined by the `Europe PMC <https://europepmc.org/>`_ project from the full text of the article. The `go structure <output#go>`_.

  .. _theAbstract:
theAbstract
  The abstract of the publication. The part is called "theAbstract" instead of just "abstract", because "abstract" is a reserved keyword in the Java programming language. The `abstract structure <output#abstract>`_.

  .. _fulltext:
fulltext
  The full text of the publication. The part includes the title and abstract of the publication in the beginning of the content string. All the main content of the article's full text is included, from introduction to conclusions. Captions of figures and tables and descriptions of supplementary materials are also included. From back matter, the glossary, notes and misc sections are usually included. But acknowledgments, appendices, biographies, footnotes, copyrights and, most importantly, references are excluded, whenever possible. If fulltext is obtained from a PDF, then everything is included. In the future, it could be useful to include all these parts of full text, like references, but in a structured way. The `fulltext structure <output#fulltext>`_.

**************************
Fetching webpages and docs
**************************

A `webpage <output#content-of-webpages>`_ or `doc <output#content-of-docs>`_ is also got using the method described in `Getting a HTML document`_ (or `Getting a PDF document`_ if the webpage or doc URL turns out to be a link to a PDF file). Webpage and doc fields that can be filled from the fetched content using `scraping rules <scraping>`_ are the `webpage title <output#webpage-title>`_, the `webpage content <output#webpage-content>`_, `license <output#license>`_ and `language <output#language>`_. Other fields are filled with metadata during the fetching process, the whole structure can be seen in `webpages <output#webpages>`_ section of the output documentation. If no `scraping rules <scraping>`_ are present for the webpage or doc then the `webpage content <output#webpage-content>`_ will be the entire string parsed from the fetched HTML and the `webpage title <output#webpage-title>`_ will be the content inside the ``<title>`` tag. Whether the webpage or doc is fetched with JavaScript support or not can also be influenced with `scraping rules <scraping>`_. A webpage or doc can also be fetch using rules specified on the command line with the command ``--fetch-webpage-selector`` (see `Print a web page <cli#print-a-web-page>`_).

The same publication can be fetched multiple times, with each fetching potentially adding some missing content to the existing publication. In contrast, a webpage or doc is always fetched from scratch. If the resulting `webpage or doc is final <output#webpage-final>`_ and a corresponding webpage or doc already exists, then this existing entry will be overwritten. An existing webpage or doc will also be overwritten, if the new entry is non-final (but not empty) and the old entry is non-final (and potentially empty) and if both new and old entries are empty.

*********
Can fetch
*********

The methods for fetching `publications <output#publications>`_, `webpages <output#webpages>`_ and `docs <output#docs>`_ are always given a publication, webpage or doc as parameter. If a publication, webpage or doc is fetched from scratch, then an initial empty entry is supplied. Each time, these methods have to determine if a publication, webpage or doc can be fetched or should the fetching be skipped this time. The fetching will happen if any of the following conditions is met:

* `fetchTime <output#fetchtime>`_ is ``0``, this is only true for initial empty entries;
* the `publication is empty <output#publication-empty>`_ or the `webpage or doc is empty <output#webpage-empty>`_ and `emptyCooldown <cli#emptycooldown>`_ is not negative and at least `emptyCooldown <cli#emptycooldown>`_ minutes have passed since `fetchTime <output#fetchtime>`_;
* the `publication is final <output#publication-final>`_ or the `webpage or doc is final <output#webpage-final>`_ (and they are not empty) and `nonFinalCooldown <cli#nonfinalcooldown>`_ is not negative and at least `nonFinalCooldown <cli#nonfinalcooldown>`_ minutes have passed since `fetchTime <output#fetchtime>`_;
* the entry has a `fetchException <output#fetchexception>`_ and `fetchExceptionCooldown <cli#fetchexceptioncooldown>`_ is not negative and at least `fetchExceptionCooldown <cli#fetchexceptioncooldown>`_ minutes have passed since `fetchTime <output#fetchtime>`_;
* the entry is empty or non-final or has a `fetchException <output#fetchexception>`_ and either `retryCounter <output#retrycounter>`_ is less than `retryLimit <cli#retrylimit>`_ or `retryLimit <cli#retrylimit>`_ is negative.

If it was determined that fetching happens, then `fetchTime <output#fetchtime>`_ is set to the current time and `retryCounter <output#retrycounter>`_ is reset to ``0`` if any condition except the last is met. If only the last condition (about `retryCounter <output#retrycounter>`_ and `retryLimit <cli#retrylimit>`_) is met, then `retryCounter <output#retrycounter>`_ is incremented by ``1`` (and `fetchTime <output#fetchtime>`_ is left as is, meaning that `fetchTime <output#fetchtime>`_ does not necessarily show the time of the last fetching, but only the time of the initial fetching or the time when fetching happened because one of the cooldown timers expired).

The `fetchException <output#fetchexception>`_ is set to ``false`` in the beginning of each fetching and it is set to ``true`` if some certain types of errors happen during fetching, some such error conditions are described in `Getting a HTML document`_. `fetchException <output#fetchexception>`_ can be set to ``true`` also by the method described in `Getting a PDF document`_ and the custom method getting the `Unpaywall`_ resource.
