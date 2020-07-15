### Where is the old project page from [project.carrot2.org](https://project.carrot2.org)?

Well, it's become a bit outdated. We've decided to move everything to GitHub because it 
saves some of our time on maintenance of auxiliary services (bug tracker, pull requests, wiki pages).

We've moved some of the content to this wiki, but removed parts that just didn't carry
enough relevance.

### Can Carrot2 crawl my website?

No. Carrot2 can cluster documents (including search results) that are fed to it
but it doesn't have a crawler or document retrieval engine. You can check
out [Apache Nutch](https://nutch.apache.org/) in combination with
[Apache Solr](https://lucene.apache.org/solr/) or [Elasticsearch](https://github.com/elastic/elasticsearch)
both of which have Carrot2 plugins for clustering search results.

### Can I use Carrot2 to cluster something else than search results?

Absolutely. Carrot2 came about as a framework for building search results clustering
algorithms but these should successfully cluster larger numbers of documents. Experiment
and see if it works for you.

### Can I force Carrot2 to cluster my documents to some predefined clusters or labels?

No. Assigning documents to a set of predefined categories is a problem called
text classification (categorization) and Carrot2 was not designed to solve it.
For text classification components you may want to see the 
[LingPipe project](http://www.alias-i.com/lingpipe/),
[Apache Mahout](https://mahout.apache.org/) or any other classification 
algorithm.

### How does Carrot2 clustering scale with respect to the number and length of documents?

Carrot2 algorithms perform clustering using stateless, in-memory data structures. These are
fast but come with tradeoffs. As a rule of thumb, Carrot2 should
successfully deal with thousands of documents, a few paragraphs each.
For algorithms designed to process millions of documents, you may want to check 
other text analytics packages (like [Lingo4G](https://carrotsearch.com/lingo4g/)).

### Can I use Carrot2 in a commercial project?

Yes. Carrot2 is licensed under Apache Software License and uses
dependencies with compatible licenses so it can be used in commercial
projects without any limitations.

### Can I get the source code of the visualizations used by DCS frontend demo?

The source code of these visualization is not publicly available. For
a fully brandable version, please see the [Circles](https://carrotsearch.com/circles)
or [FoamTree](https://carrotsearch.com/foamtree)
interative visualizations from Carrot Search.

### How do I set up, modify or get the output similar to what I see on [search.carrot2.org](https://search.carrot2.org)?

The source code of this application is included with the project, feel free to reuse it in any way you like.

### Why do I get limit exceeded errors when I search on [search.carrot2.org](https://search.carrot2.org)?

We provide the search interface as a demo of the technology and we use partnership with 
a company called [Comcepta (eTools)](https://www.comcepta.com) which provides us with a
limited number of free search requests. Unfortunately some people have been abusing this
free service and we had to introduce per-IP limitations.

If you wish to extend your query limits please install Carrot2
locally or contact Comcepta for custom query limit arrangements.

[//]: How can I try Carrot2 with my own data?
[//]: How can I integrate Carrot2 with my software?
