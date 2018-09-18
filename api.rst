
#######################
5 Programming reference
#######################

In addition to command line usage, documented in section `Command-line interface manual <cli.rst>`_, PubFetcher can be used as a library. This section is a short overview of the public interface of the source code that constitutes PubFetcher. Documentation in the code itself is currently sparse.

*****************************************************************************************************************************************************
Package `pubfetcher.core.common <https://github.com/edamontology/pubfetcher/tree/master/core/src/main/java/org/edamontology/pubfetcher/core/common>`_
*****************************************************************************************************************************************************

`BasicArgs <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/java/org/edamontology/pubfetcher/core/common/BasicArgs.java>`_ is the abstract class used as base class for FetcherArgs and FetcherPrivateArgs and other command line argument classes in "org.edamontology" packages that use `JCommander <http://jcommander.org/>`_ for command line argument parsing and `Log4J2 <https://logging.apache.org/log4j/2.x/>`_ for logging. It provides the -h/--help and -l/--log keys and functionality.

`FetcherArgs <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/java/org/edamontology/pubfetcher/core/common/FetcherArgs.java>`_ and `FetcherPrivateArgs <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/java/org/edamontology/pubfetcher/core/common/FetcherPrivateArgs.java>`_ are classes encapsulating the parameters described in `Fetching <cli#fetching>`_ and `Fetching private <cli#fetching-private>`_.

`IllegalRequestException <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/java/org/edamontology/pubfetcher/core/common/IllegalRequestException.java>`_ is a custom Java runtime exception thrown if there are problems with the user's request. The exception message can be output back to the user, for example over a web API.

`Version <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/java/org/edamontology/pubfetcher/core/common/Version.java>`_ contains the name, URL and version of the program. These are read from the project's properties file, found at the absolute resource `/project.properties <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/resources/project.properties>`_.

The main class of interest for a potential library user is however `PubFetcher <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/java/org/edamontology/pubfetcher/core/common/PubFetcher.java>`_. This class contains most of the public methods making up the PubFetcher API. Currently, it is also the only class documented using Javadoc. Some of the methods (those described in `Publication IDs`_ and Miscellaneous_) can be called from PubFetcher-CLI.

***************************************************************************************************************************************************************
Package `pubfetcher.core.db <https://github.com/edamontology/pubfetcher/tree/master/core/src/main/java/org/edamontology/pubfetcher/core/db>`_ (and subpackages)
***************************************************************************************************************************************************************

The `Database <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/java/org/edamontology/pubfetcher/core/db/Database.java>`_ class can be used to initialise a database file, put content to or get or remove content from the database file, get IDs contained or ask if an ID is contained in the database file or compact a database file. The class abstracts away the currently used underlying database system (`MapDB <http://www.mapdb.org/>`_). The structure of the database is described in section Database_. Some methods (those described in Database_) can be called from PubFetcher-CLI.

`DatabaseEntry <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/java/org/edamontology/pubfetcher/core/db/DatabaseEntry.java>`_ is the base class for Publication and Webpage. It contains the methods canFetch and updateCounters whose logic is explained in `Can fetch`_.

`Publication <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/java/org/edamontology/pubfetcher/core/db/publication/Publication.java>`_, `Webpage <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/java/org/edamontology/pubfetcher/core/db/webpage/Webpage.java>`_ and most other classes in the pubfetcher.core.db packages are the entities stored in the database. These classes contain methods to get and set the value of their fields and methods to output content fields in plain text, HTML or JSON, with or withour metadata fields. Their structure is explained in Content_.

The `PublicationIds <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/java/org/edamontology/pubfetcher/core/db/publication/PublicationIds.java>`_ class encapsulates publication IDs that can be stored in the database. Its structure is explained in `IDs of publications`_.

The `PublicationPartType <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/java/org/edamontology/pubfetcher/core/db/publication/PublicationPartType.java>`_ enumeration of possible publication types is explained in `Publication types`_.

*********************************************************************************************************************************************************
Package `pubfetcher.core.fetching <https://github.com/edamontology/pubfetcher/tree/master/core/src/main/java/org/edamontology/pubfetcher/core/fetching>`_
*********************************************************************************************************************************************************

`Fetcher <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/java/org/edamontology/pubfetcher/core/fetching/Fetcher.java>`_ is the main class dealing with fetching. Its logic is explained in `Fetching logic`_.

Fetcher contains the public method getDoc, which is described in `Getting a HTML document`_. The getDoc method, but also the getWebpage method and the updateCitationsCount method can be called from PubFetcher-CLI as seen in `Print a web page`_ and `Update citations count`_.

The Fetcher methods initPublication and initWebpage must be used to construct a Publication and Webpage. Then, the methods getPublication and getWebpage can be used to fetch the Publication and Webpage. But instead of these init and get methods, the getPublication, getWebpage and getDoc methods of class `PubFetcher <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/java/org/edamontology/pubfetcher/core/common/PubFetcher.java>`_ should be used, when possible.

The `HtmlMeta <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/java/org/edamontology/pubfetcher/core/fetching/HtmlMeta.java>`_ class is explained in Meta_ and the `Links <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/java/org/edamontology/pubfetcher/core/fetching/Links.java>`_ class in Links_.

The pubfetcher.core.fetching package also contains the classes related to testing: `FetcherTest <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/java/org/edamontology/pubfetcher/core/fetching/FetcherTest.java>`_ and `FetcherTestArgs <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/java/org/edamontology/pubfetcher/core/fetching/FetcherTestArgs.java>`_. These are explained in `Testing of rules`_.

*****************************************************************************************************************************************************
Package `pubfetcher.core.scrape <https://github.com/edamontology/pubfetcher/tree/master/core/src/main/java/org/edamontology/pubfetcher/core/scrape>`_
*****************************************************************************************************************************************************

Classes in this package deal with scraping, as explained in the `Scraping rules`_ section.

The public methods of the `Scrape <https://github.com/edamontology/pubfetcher/blob/master/core/src/main/java/org/edamontology/pubfetcher/core/scrape/Scrape.java>`_ class can be called from PubFetcher-CLI using the parameters shown in `Scrape rules`_.

************************************************************************************************************************************
Package `pubfetcher.cli <https://github.com/edamontology/pubfetcher/tree/master/cli/src/main/java/org/edamontology/pubfetcher/cli>`_
************************************************************************************************************************************

The command line interface of PubFetcher, that is PubFetcher-CLI, is implemented in package pubfetcher.cli. Its usage is the topic of the first section `Command-line interface manual`_.

The functionality of PubFetcher-CLI can be extended by implementing new operations in a new command line tool, where the public run method of the `PubFetcherMethods <https://github.com/edamontology/pubfetcher/blob/master/cli/src/main/java/org/edamontology/pubfetcher/cli/PubFetcherMethods.java>`_ class can then be called to pull in all the functionality of PubFetcher-CLI. One of the main reasons to do this is to implement some new way of getting publication IDs and webpage/doc URLs. These IDs and URLs can then be passed to the run method of PubFetcherMethods as the lists externalPublicationIds, externalWebpageUrls and externalDocUrls. One example of such functionality extension is the `EDAMmap-Util <https://github.com/edamontology/edammap/tree/master/util>`_ tool (see its `UtilMain <https://github.com/edamontology/edammap/blob/master/util/src/main/java/org/edamontology/edammap/util/UtilMain.java>`_ class).

********************************************************************************************************************************
Configuration `resources/log4j2.xml <https://github.com/edamontology/pubfetcher/blob/master/cli/src/main/resources/log4j2.xml>`_
********************************************************************************************************************************

The PubFetcher-CLI Logging_ configuration file `log4j2.xml <https://github.com/edamontology/pubfetcher/blob/master/cli/src/main/resources/log4j2.xml>`_ specifies how logging is done and how the `Log file`_ will look like.
