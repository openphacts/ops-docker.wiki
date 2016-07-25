> Q: How can I update RDF datasets in Open PHACT's RDF store?

We'll assume you have already [installed Open PHACTS](https://github.com/openphacts/ops-docker) using Docker, and that you have [Virtuoso](http://virtuoso.openlinksw.com/) running as the Docker container `ops-virtuoso`, exposed on http://localhost:3003/sparql (or equivalent hostname).

The RDF data loaded in Open PHACTS come from [different sources](https://github.com/openphacts/ops-platform-setup/blob/2.0.0/data-sources/README.md) - some of which require manual download or transformation. 

Each dataset is kept in a different [named graphs](https://github.com/openphacts/ops-platform-setup/blob/2.0.0/data-sources/README.md#how-many-triples) in Virtuoso, meaning we can query them separately. For instance, on http://localhost:3003/sparql try this query to count triples in the Uniprot graph:

```sparql
SELECT COUNT(*) WHERE { 
    GRAPH <http://purl.uniprot.org> {
      ?s ?p ?o.
    }
}
```

The query might take some seconds to execute the first time if the Virtuoso server has recently been restarted.

| count?  |
| ------- |
| 1234    |

## Overview

In short, updating a data source consists of:

1. Download/generate the updated RDF data
2. Drop the old GRAPH
3. Load RDF into Virtuoso  (NOTE: this could take several hours or even days)
4. Download/generate any updated linksets
5. Load updated linksets to Identity Mapping Service
6. If the RDF has changed in structure (e.g. vocabulary changes), update affected queries in the API
7. Test that API calls that worked before still work as expected (allowing for actual data change)

As a running example this page uses [Uniprot](http://www.uniprot.org/), but the process will be similar for each of the data sources.


## What data source?

So let's say we want to update Uniprot, which we find in the [Open PHACTS 2.0 data sources](https://github.com/openphacts/ops-platform-setup/blob/2.0.0/data-sources/README.md#uniprot-on-20151116-release-2015_11) as being version `2015_11`, however [latest version](ftp://ftp.uniprot.org/pub/databases/uniprot/relnotes.txt) is `2016_07`.

Note that Uniprot is a special case for Open PHACTS, because although you can download all of the [Uniprot RDF](ftp://ftp.uniprot.org/pub/databases/uniprot/current_release/rdf/), that is 128 GB - compressed as `rdf.xz`, which mean it would require something like 2 TB just for loading. The queries used by Open PHACTS luckily only require a much smaller subset of this, about 7.9 GB as `rdf.gz`.

Still, just parsing may take many hours, so for demonstration purposes this tutorial downloads a small subset.

## Download data

The [Uniprot data source](https://github.com/openphacts/ops-platform-setup/blob/2.0.0/data-sources/README.md#uniprot-on-20151116-release-2015_11) is described as:

```
curl -d 'query=reviewed%3ayes&force=yes&format=rdf' http://www.uniprot.org/uniprot/ > swissprot_20151116.rdf.xml
curl -d 'query=reviewed%3ayes&force=yes&format=rdf' http://www.uniprot.org/uniparc/ > uniparc_20151116.rdf.xml
curl -d 'sort=&desc=&query=reviewed%3ayes&fil=&format=rdf&force=yes' http://www.uniprot.org/uniref/ > uniref_20151116.rdf.xml
```

That is three separate queries against [Uniprot API](http://www.uniprot.org/help/programmatic_access), which return the result as RDF based on the latest release.   So if we run those queries again today we should get the latest Uniprot data.

Note that executing the above query download can take multiple hours, so in this tutorial we will cheat a bit to make a small subset.  The Uniprot query can be accessed in the browser for each of those three sources:

* http://www.uniprot.org/uniprot/
* http://www.uniprot.org/uniparc/ 
* http://www.uniprot.org/uniref/

You may notice that all three queries filter crucially by `reviewed%3ayes` - that is `reviewed:yes` in the search box.

* http://www.uniprot.org/uniprot/?query=reviewed%3Ayes&sort=score
* http://www.uniprot.org/uniparc/?query=reviewed%3Ayes&sort=score
* http://www.uniprot.org/uniref/?query=reviewed%3Ayes&sort=score

This filters to only include the the Swiss-prot manually reviewed entries of Uniprot, which as you see drastically reduces the result size:

| Data source | Reviewed | Unreviewed | Total | 
| ----------- | -------- | ---------- | ----- |
| [uniprot](http://www.uniprot.org/uniprot/) |  [551,705](http://www.uniprot.org/uniprot/?query=*&fil=reviewed%3Ayes) | [65,378,749 ](http://www.uniprot.org/uniprot/?query=*&fil=reviewed%3Ano) | [65,930,454](http://www.uniprot.org/uniprot/?query=*&fil=)
| [uniparc](http://www.uniprot.org/uniparc/) |  [551,705](http://www.uniprot.org/uniparc/?query=*&fil=reviewed%3Ayes) | [65,378,749 ](http://www.uniprot.org/uniparc/?query=*&fil=reviewed%3Ano) | [65,930,454](http://www.uniprot.org/uniparc/?query=*&fil=)
| [uniref](http://www.uniprot.org/uniref/) |  [551,705](http://www.uniprot.org/uniprot/?query=*&fil=reviewed%3Ayes) | [65,378,749 ](http://www.uniprot.org/uniref/?query=*&fil=reviewed%3Ano) | [65,930,454](http://www.uniprot.org/uniref/?query=*&fil=)



