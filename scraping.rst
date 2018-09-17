
################
4 Scraping rules
################

********
Scraping
********

After `Getting a HTML document`_ is done, we receive a jsoup `Document <https://jsoup.org/apidocs/org/jsoup/nodes/Document.html>`_ from it. Then, the jsoup CSS-like (not XPath) element `Selector <https://jsoup.org/apidocs/org/jsoup/select/Selector.html>`_ can be used to select parts of the HTML or XML document for filling corresponding fields of a publication, webpage or doc. See also documentation at https://jsoup.org/cookbook/extracting-data/selector-syntax. Note that, extracting content from XMLs received from an API is not really scraping, just the same interface and jsoup methods are used for both website HTMLs and API XMLs for simplicity.

In case of publications, only publication parts specified by --fetch-part_ or not specified by --not-fetch-part_ will be extracted (except IDs which are always extracted). If neither --fetch-part_ nor --not-fetch-part_ is specified then all publication parts will be extracted. All other publication fields (that are not publication parts) are always extracted, when present.

For publication IDs, only the first ID found using the selector is extracted. Any "pmid:", "pmcid:", "doi:" prefix, case-insensitively and ignoring whitespace, is removed from the extracted ID and the ID set to the corresponding publication part, if valid. Problems, like not finding any content for the specified selector or an ID being invalid, are logged. For title, also only the first found content using the selector is extracted. A few rare publications have also a subtitle -- this is extracted separately and appended to the title with separator " : ". If the publication title, or any other publication part besides the IDs, is already final or the supplied selector is empty, then no extraction is attempted. For publication keywords, all elements found by the selector are used, each element being a separate keyword. But sometimes, the extracted string can be in the form "keywords: word1, word2", in which case the prefix is removed, case-insensitively and ignoring whitespace, and the keywords split on ",". The keyword separator could also be ";" or "|". For abstracts, all elements found by the selector are also extracted and concatenated to a final string, with "\n\n" (two line breaks) separating the elements. The same is done for fulltexts, but in addition the title, subtitle and abstract selectors are supplied to the fulltext selection method as the fulltext part must also contain the title and abstract before the full text.

For the publication fields journalTitle_, pubDate_ and citationsCount_, the first element found by the supplied selector is extracted. The date in pubDate_ may be broken down to subelements "Year", "Month" and "Day" in the XML. For correspAuthor_, complex built-in selectors and extraction logic are needed, as the corresponding authors can be marked and additional data about them supplied in a variety of non-trivial ways in different journals.

For the resources `Europe PMC`_, `Europe PMC fulltext`_, `Europe PMC mined`_, `PubMed XML`_, PubMed HTML`_ and `PubMed Central`_, the selector strings specifying how to extract publication title, keywords etc are currently hardcoded, as the format of these resources is hopefully fairly static. But for the multitude of DOI_ resources and sites found in `Links`_, the selectors are put in a configuration file (described in `Journals YAML`_), as fairly often the format of a few sites can change.

For webpages and docs, there are no hardcoded selectors and all of them must be specified in a configuration file (described in `Webpages YAML`_).

*************
Rules in YAML
*************

Scraping rules for journal web pages (resolved from DOI_ or in `Links`_) and webpages_/docs_ are specified in YAML configuration files. YAML parsing support is implemented using `SnakeYAML <https://bitbucket.org/asomov/snakeyaml>`_.

There are built-in rules for both journal sites (in `journals.yaml <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/resources/scrape/journals.yaml>`_) and webpages/docs (in `webpages.yaml <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/resources/scrape/webpages.yaml>`_). For adding scraping rules to non-supported sites, the location of a custom configuration file can be specified by the user: for journals using the parameter --journalsYaml_ and for webpages/docs using the parameter --webpagesYaml_. In addition to adding rules, the default rules can be overridden. To do that, the top-level keys of the rules to be overridden must be repeated in the custom configuration file and the new desired values specified under those keys.

In case of problems in the configuration file, either errors in the YAML syntax itself or mistakes in adhering to the configuration format specified below, the starting of PubFetcher is aborted and a hopefully helpful error message output to the log.

The syntax of regular expressions used in the configuration file is as defined in Java, see documentation of the Pattern class: https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html. If the regex is meant to match an URL, then the string '(?i)^https?://(www\.)?' is automatically put in front of the specified regular expression, except when the regular expression already begins with '^'.

Journals YAML
=============

Scraping rules for journal web pages (resolved from DOI_ or in `Links`_). To see an example of a journals YAML, the built-in rules file `journals.yaml <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/resources/scrape/journals.yaml>`_ can be consulted.

A journals YAML configuration file must have three sections (separated by "---"): regex_, site_ and javascript_.

regex
-----

Entries in this section are in the form "regex: site". If the specified regular expression "regex" has a match with the URL resolved from DOI_ or the URL of the link taken from Links_, then the corresponding value "site" will be the name of the rules used for scraping the web page at the URL. The mentioned URL is the final URL, i.e. the URL obtained after following all potential redirections. The rules for "site" must be present in the next section site_. If multiple regular expressions have a match with the URL, then the "site" will be taken from the last such "regex".

If none of the regular expressions have a match with the URL, then no rules could be found for the site. In that case, the extracted title_ will have type webpage_ and as content the text value (until the first "|") of the document's ``title`` element and the extracted fulltext_ will have type webpage_ and as content the entire text parsed from the document. The extracted title_ and fulltext_ will fill corresponding publication parts if these parts were requested (as determined by --fetch-part_ or --not-fetch-part_) and conditions described at the end of `Publication types`_ are met. No other publication parts besides title_ and fulltext_ can potentially be filled if no scraping rules are found for a site.

Different publishers might use a common platform, for example HighWire. In such cases the different "regex" for matching article web pages of these different publishers might point to a common "site" with rules for that common platform.

The --scrape-site_ command can be used to test which site is found from loaded configuration files for the supplied URL.

site
----

Entries in this section are in the form "site: rulesMap". Each rule name "site" in this section must be specified at least once in the previous section regex_. In case of duplicate rule names "site", the last one will be in effect. The custom configuration file specified using --journalsYaml_ is parsed after the built-in rules in journals.yaml, which means that by using the same rule name in the custom configuration file the corresponding rules of the built-in file can be overridden.

The "rulesMap" must be in the form "ScrapeSiteKey: selector". The "selector" is the jsoup CSS-like element `Selector <https://jsoup.org/apidocs/org/jsoup/select/Selector.html>`_ for selecting one or multiple elements in the document, with what will be done with the extracted content depending on "ScrapeSiteKey". In case of duplicate "ScrapeSiteKey", the "selector" from the last one will be in effect.

When writing the "selector", then care should be taken to not select an element (or parts of it) multiple times. For example, the selector "p" will select a ``<p>`` element, but also any potential sub-paragraphs ``<p>`` of that element, thus resulting in duplicate extracted content.

Extracted content will have the type doi_, if the site's URL was resolved from DOI_, or the type attached to the link taken from Links_. The content could be used to fill the corresponding publication part, but only if the part is requested as determined by --fetch-part_ or --not-fetch-part_ and certain other condition are met (as described at the end of `Publication types`_).

The key "ScrapeSiteKey" must be one of the following:

pmid
  Its value is the selector string for the pmid_ of the publication. Only the first element found using the selector is extracted and any prefix in the form "pmid:", case-insensitively and ignoring whitespace, is removed from the element's text. A PMID is rarely found in journal article web pages.
pmcid
  Analogous to the pmid selector, except for the pmcid_ of the publication.
doi
  Analogous to the pmid selector, except for the doi_ of the publication. A DOI is quite often found in journal article web pages. Usually a DOI was used to arrive at the site, so the doi selector usually does not provide new information, but it can upgrade the type of the doi_ part (from external_ to doi_ or link_oadoi_ for example).
title
  Selector string for the title_ of the publication. Only the first element found using the selector is extracted. If the title_ is already final or the selector is empty, then no extraction is attempted (the same is also true for keywords, abstract and fulltext).
subtitle
  Selector string for a rarely occuring subtitle. Text from the first element found using the selector is appended to the text found using the title selector with separator " : ".
keywords
  Selector string for keywords_. All elements found using the selector are extracted, each element being a separate keyword.
keywords_split
  Selector string for keywords_. All elements found using the selector are extracted, but differently from the "keywords" selector above, the text in each element can be in the form "keywords: word1, word2". In that case, the potentially existing prefix "keywords:" is removed, case-insensitively and ignoring whitespace, and the following string split to separate keywords at the separator "," (and ";" and "|"). If both the "keywords" and "keywords_split" are specified, then the "keywords" selector is attempted before.
abstract
  Selector string for theAbstract_.  All elements found using the selector are extracted and concatenated to a final string, with "\n\n" (two line breaks) separating the elements.
fulltext
  Selector string for fulltext_.  All elements found using the selector are extracted and concatenated to a final string, with "\n\n" (two line breaks) separating the elements. The selector must not extract the title and abstract from the site, as when putting together the fulltext_ of the publication, content extracted using the "title", "subtitle" and "abstract" selectors are used for the title and abstract that must be present in the beginning of the fulltext_ part and the "fulltext" selector is used for extracting the remaining full text from the site. Of the remaining full text, everything from introduction to conclusions should be extracted, however most following back matter and metadata, like acknowledgments, author information, author contributions and, most importantly, references, should be excluded. This is currently vaguely defined, but some content should still be included, like descriptions of supplementary materials and glossaries.
fulltext_src
  Sometimes, the full text of the publication is on a separate web page. So the URL of that separate page should be found out to later visit that page and extract the full text (and possibly other content) from it, using a different set of rules (mapped to by a different regex). In some cases, finding the URL of this separate page can be done by some simple transformations of the current URL. The transformation is done by replacing the first substring of the URL that matches the regular expression given in "fulltext_src" with the replacement string given in "fulltext_dst". If this replacement occurs and results in a new valid URL, then this URL is added to Links_ (with type equal to the current type) for later visiting.
fulltext_dst
  The replacement string for the URL substring matched using "fulltext_src". Must be specified if "fulltext_src" is specified (and vice versa).
fulltext_a
  Sometimes, the separate web page of the publication's full text can be linked to somewhere on the current page. This key enables to specify a selector string to extract those links: all elements (usually <a>) found using the selector are extracted and the value of their "href" attribute added to Links_ with type equal to current type, if the value of "href" is a valid URL.
pdf_src
  Sometimes, the full text of the publication can be found in a PDF file. The URL of that PDF could be constructed analogously to the "fulltext_src" and "fulltext_dst" system: the first substring of the current URL that matches the regular expression given in "pdf_src" is replaced with the replacement string given in "pdf_dst" and if the result is a new valid URL, it is added to Links_. The type of the link will be the corresponding PDF type of the current type (e.g., type pdf_doi_ corresponds to type doi_).
pdf_dst
  The replacement string for the URL substring matched using "pdf_src". Must be specified if "pdf_src" is specified (and vice versa).
pdf_a
  Selector string to extract all full text PDF links on the current page. All elements (usually <a>) found using the selector are extracted and the value of their "href" attribute added to Links_, if the value of "href" is a valid URL. The type of the link will be the corresponding PDF type of the current type (e.g., type pdf_doi_ corresponds to type doi_). If possible, the "pdf_a" selector should probably be prefered over "pdf_src" and "pdf_dst", as sometimes the PDF file can be missing or inaccessible and then "pdf_a" selector will correctly fail to add any links, but "pdf_src" and "pdf_dst" will add a manually constructed, but non-existing link to Links_.

The --scrape-selector_ command can be used to test which selector string from loaded configuration files will be in effect for the supplied URL and ScrapeSiteKey.

javascript
----------

As mentioned in `Getting a HTML document`_, either the `jsoup <https://jsoup.org/>`_ or `HtmlUnit <http://htmlunit.sourceforge.net/>`_ library can be used for fetching a HTML document, with one difference being that HtmlUnit supports executing JavaScript, which jsoup does not. But as running JavaScript is very slow with HtmlUnit, then jsoup is the default and JavaScript is turned on only for sites from which content can't be extracted otherwise. This section enables the specification of such sites.

The section is made up of a list of regular expression. If the current URL has a match with any of the regexes, then HtmlUnit and JavaScript support is used for fetching the corresponding site, otherwise jsoup (without JavaScript support) is used. The current URL in this case is either the first URL resolved from DOI_ (there might be additional redirection while fetching the site) or the URL of a link from Links_ (again, this URL might change during fetching, so a different regex might be needed to apply scraping rules to the site at the final URL).

The --scrape-javascript_ command can be used to test if JavaScript will be enabled for the supplied URL.

Webpages YAML
=============

Scraping rules for webpages_/docs_. To see an example of a webpages YAML, the built-in rules file `webpages.yaml <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/resources/scrape/webpages.yaml>`_ can be consulted.

In contrast to the journals YAML, there is only one section in the webpages YAML.

The keys in the webpages YAML must be valid Java regular expressions. If such a regex has a match with the finalUrl of a webpage_ or doc_, then rules corresponding to that key are applied to extract content from the corresponding fetched document. If multiple regular expressions have a match with the URL, then the rules will be taken from the last such regex key (this enables overriding of built-in rules using the custom configuration file specified by --webpagesYaml_). If no regular expressions have a match with the URL, then scraping rules for the webpage or doc are no found and the title_ will be the text value of the document's ``title`` element and the content_ will be the entire text parsed from the document.

Each rule under the regex key must be in the form "ScrapeWebpageKey: selector". The "selector" is the jsoup CSS-like element `Selector <https://jsoup.org/apidocs/org/jsoup/select/Selector.html>`_ for selecting one or multiple elements in the document, with what will be done with the extracted content depending on "ScrapeWebpageKey". In case of duplicate "ScrapeWebpageKey", the "selector" from the last one will be in effect. When writing the "selector", then care should be taken to not select an element (or parts of it) multiple times. For example, the selector "p" will select a ``<p>`` element, but also any potential sub-paragraphs ``<p>`` of that element, thus resulting in duplicate extracted content.

The key "ScrapeWebpageKey" must be one of the following:

title
  Its value is the selector string for the title_ of the webpage or doc. Only the first element found using the selector is extracted. If the selector is missing or empty, then title_ will be empty.
content
  Selector string for the content_ of the webpage or doc.  All elements found using the selector are extracted and concatenated to a final string, with "\n\n" (two line breaks) separating the elements. If the selector is missing or empty, then all content of the fetched document will be discarded and content_ will be empty.
javascript
  This key enables turning on JavaScript support, similarly to the javascript_ section in the journals YAML. If its value is "true" (case-insensitively), then fetching will be done using HtmlUnit and JavaScript support is enabled, in case of any other value fetching will be done using jsoup and executing JavaScript is not supported. In contrast to other "ScrapeWebpageKey" keys, the value of this key is taken from the rule found using matching to the startUrl_ (and not finalUrl_) of the webpage or doc. If the javascript key is missing, then JavaScript support is not enabled, but if after fetching the document without JavaScript support there are no scraping rules corresponding to the found finalUrl_ and the entire text content of the fetched document is smaller than --webpageMinLengthJavascript_ or a <noscript> tag is found in it, or alternatively, scraping rules are present for the found finalUrl_ and the "javascript" key has a "true" value there, then fetching of the document will be repeated, but this time with JavaScript support.
license
  Selector string for license_. Only the first element found using the selector is extracted.
language
  Selector string for language_. Only the first element found using the selector is extracted.

The --scrape-webpage_ command can be used to print the rules that would be used for the supplied URL.

****************
Testing of rules
****************

Currently, PubFetcher has no tests or any framework for testing its functionality, except for the scraping rule testing described here. Scraping rules should definitely be tested from time to time, because they depend on external factors, like publishers changing the coding of their web pages.

Tests for `journals.yaml <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/resources/scrape/journals.yaml>`_ are at `journals.csv <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/resources/scrape/journals.csv>`_ and tests for `webpages.yaml <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/resources/scrape/webpages.yaml>`_ are at `webpages.csv <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/resources/scrape/webpages.csv>`_. If new rules are added to a YAML, then tests covering them should be added to the corresponding CSV. In addition, tests for hardcoded rules of some other resources can be found in the `resources/test <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/resources/test/>`_ directory. All Resources_ except Meta_ are covered.

The tests files are in a simplified CSV format. The very first line is always skipped and should contain a header explaining the columns. Empty lines, lines containing only whitespace and lines starting with "#" are also ignored. Otherwise, each line describes a test and columns are separated using ",". Any quoting of fields is not possible and not necessary, as fields are assumed to not contain the "," symbol. Or actually, the number of columns for a given CSV file is fixed in advance, meaning that the last field can contain the "," symbol as its value is taken to be everything from the separating "," to the end of the line.

One field must be the publication ID (pmid, pmcid or doi), or URL in case of webpages.csv, defining the entry to be fetched. The other fields are mostly numbers specifying the lengths and sizes that the different entry parts must have. Only comparing the sizes of contents (instead of the content itself or instead of using checksums) is rather simplistic, but easy to specify and probably enough to detect changes in resources that need correcting. What fields (besides the ID) are present in a concrete test depend on what can be obtained from the corresponding resource.

Possible fields for publications are the following: length of publication parts pmid_, pmcid_, doi_, title_, theAbstract_ and fulltext_; size (i.e., number of keywords) of publication parts keywords_, mesh_, efo_ and go_; length of the entire correspAuthor_ string (all corresponding authors separated by ";") and length of the journalTitle_; number of visitedSites_; value of the string pubDate_; value of the boolean oa_ (1 for ``true`` and 0 for ``false``). Every field is a number, except pubDate_ where the actual date string must be specified (e.g., "2018-08-24"). Also, the number of visitedSites_ here is not the actual number of sites visited, but the number of links that were found on the tested page and added manually to the publication by the test routine. For webpages.csv, the fields (beside the ID/URL) are the following: length of title_, content_, license_ and language_.

The progress of running tests of a CSV is logged. If all tests pass, then the very last log message will be "OK". Otherwise, the last message will be the number of mismatches, i.e. number of times an actual value was not equal to the value in the corresponding field of a test. The concrete failed tests can be found by searching for "ERROR" level messages in the log.

Tests can be run using PubFetcher-CLI by supplying a parameter specified in the following table. Additionally to the --test parameters there are --print parameters that will fetch the publication or webpage and output it to stdout in plain text and with metadata. This enables to see the exact content that will be used for testing the entry. Publications are filled using only the specified resource (e.g., usage of the Meta_ resource is also disabled). Additionally, visitedSites_ will be filled manually by the --test and --print methods with all links found from the one specified resource (when applicable).

=======================  ==============  ===========
Parameter                Parameter args  Description
=======================  ==============  ===========
--print-europepmc-xml    <pmcid>         Fetch the publication with the given PMCID from the `Europe PMC fulltext`_ resource and output it to stdout
--test-europepmc-xml                     Run all tests for the `Europe PMC fulltext`_ resource (from europepmc-xml.csv)
--print-europepmc-html   <pmcid>         Fetch the publication with the given PMCID from the Europe PMC HTML resource and output it to stdout
--test-europepmc-html                    Run all tests for the Europe PMC HTML resource (from europepmc-html.csv)
--print-pmc-xml          <pmcid>         Fetch the publication with the given PMCID from the `PubMed Central`_ resource and output it to stdout
--test-pmc-xml                           Run all tests for the `PubMed Central`_ resource (from pmc-xml.csv)
--print-pmc-html         <pmcid>         Fetch the publication with the given PMCID from the PubMed Central HTML resource and output it to stdout
--test-pmc-html                          Run all tests for the PubMed Central HTML resource (from pmc-html.csv)
--print-pubmed-xml       <pmid>          Fetch the publication with the given PMID from the `PubMed XML`_ resource and output it to stdout
--test-pubmed-xml                        Run all tests for the `PubMed XML`_ resource (from pubmed-xml.csv)
--print-pubmed-html      <pmid>          Fetch the publication with the given PMID from the `PubMed HTML`_ resource and output it to stdout
--test-pubmed-html                       Run all tests for the `PubMed HTML`_ resource (from pubmed-html.csv)
--print-europepmc        <pmid>          Fetch the publication with the given PMID from the `Europe PMC`_ resource and output it to stdout
--test-europepmc                         Run all tests for the `Europe PMC`_ resource (from europepmc.csv)
--print-europepmc-mined  <pmid>          Fetch the publication with the given PMID from the `Europe PMC mined`_ resource and output it to stdout
--test-europepmc-mined                   Run all tests for the `Europe PMC mined`_ resource (from europepmc-mined.csv)
--print-oadoi            <doi>           Fetch the publication with the given DOI from the `Unpaywall`_ resource and output it to stdout
--test-oadoi                             Run all tests for the `Unpaywall`_ resource (from oadoi.csv)
--print-site             <url>           Fetch the publication from the given article web page URL (which can be a DOI link) and output it to stdout. Fetching happens like described in the DOI_ resource using the built-in rules in journals.yaml and custom rules specified using --journalYaml_.
--test-site                              Run all tests written for the built-in rules journals.yaml (from journals.csv)
--test-site-regex        <regex>         From all tests written for the built-in rules journals.yaml (from journals.csv), run only those whose site URL has a match with the given regular expression
--print-webpage          <url>           Fetch the webpage from the given URL, using the built-in rules in webpages.yaml and custom rules specified using --webpagesYaml_, and output it to stdout
--test-webpage                           Run all tests written for the built-in rules webpages.yaml (from webpages.csv)
--test-webpage-regex     <regex>         From all tests written for the built-in rules webpages.yaml (from webpages.csv), run only those whose URL has a match with the given regular expression
=======================  ==============  ===========

If --fetch-part or --not-fetch-part are specified then only the selected publication parts are filled and printed using the --print methods or tested using the --test methods. Publication fields like correspAuthor_ are always included in the printout or testing. The printing and testing operations are also affected by the Fetching_ parameters. If one of the --test methods is used, then the --log parameter should also be used to specify a log file which can later be checked for testing results.

If any larger fetching of content is planned and tests have not been run recently, then tests should be repeated (especially --test-site and --test-webpage) to find outdated rules that need updating. If testing in a different network environment then some tests might fail because of different access rights to journal content.

For testing the effect of different selectors, the --fetch-webpage-selector_ operation can be used to specify the desired selectors on the command line. This operation ignores all rules loaded from YAML configuration files.
