# Example usage of APIHarvester

## Trove API
(NB the Trove API requires the use of a developer API key, here shown as `XXXXXXX`)

To harvest metadata about maps related to "Oceania":

java -jar apiharvester.jar directory="/home/ctuohy/Downloads/oceania-maps" retries=5 url="http://api.trove.nla.gov.au/result?q=oceania&zone=map&reclevel=full" records-xpath="/response/zone/records/*" id-xpath="@url" resumption-xpath="/response/zone/records/@next" url-suffix="&key=XXXXXXX"

## XML Sitemap from APO.org

To harvest individual `url` records from an XML Sitemap.

java -jar apiharvester.jar directory="/tmp/apo" url="http://apo.org.au/sitemap.xml" records-xpath="/s:urlset/s:url" id-xpath="s:loc" resumption-xpath="/s:sitemapindex/s:sitemap/s:loc/text()" xmlns:s="http://www.sitemaps.org/schemas/sitemap/0.9" 

NB the original URL http://apo.org.au/sitemap.xml does not contain any elements matching the `records-xpath` expression (`/s:urlset/s:url`) so no records are harvested from it. However, it does contain 2 nodes matching the `resumption-xpath` expression (`/s:sitemapindex/s:sitemap/s:loc/text()`) so it causes two more URLs to be harvested, from which 47941 records _are_ found to match the `records-xpath` expression, and are therefore saved into separate XML files.

## Library of Congress OAI-PMH provider

To harvest the "Sheet Music" set from the Library of Congress, in oai_dc format:

java -jar apiharvester.jar directory=/tmp/oai-pmh xmlns:oai="http://www.openarchives.org/OAI/2.0/" url="https://memory.loc.gov/cgi-bin/oai2_0?verb=ListRecords&metadataPrefix=oai_dc&set=musdibib" records-xpath="/oai:OAI-PMH/oai:ListRecords/oai:record/oai:metadata/*" id-xpath="../../oai:record/oai:header/oai:identifier" resumption-xpath="concat(substring('oai2_0?verb=ListRecords&resumptionToken=', 1, string-length('oai2_0?verb=ListRecords&resumptionToken=') * count(/oai:OAI-PMH/oai:ListRecords/oai:resumptionToken/text())), /oai:OAI-PMH/oai:ListRecords/oai:resumptionToken)" indent=yes

NB the `resumption-xpath` parameter returns a zero-length string in the event that the `oai:resumptionToken` element is empty; this terminates the harvest.

## XMLFiles.com example

Harvest 26 records from the single file http://www.xmlfiles.com/examples/cd_catalog.xml

java -jar apiharvester.jar directory="cd" url="http://www.xmlfiles.com/examples/cd_catalog.xml" records-xpath="/CATALOG/CD" id-xpath="concat(TITLE, '_', ARTIST)"

## RSS feed

Harvest only the posts about "Linked Data" from Conal Tuohy's blog's RSS feed at http://conaltuohy.com/feed

java -jar apiharvester.jar directory="/tmp/rss" url="http://conaltuohy.com/feed" records-xpath="/rss/channel/item[category='Linked Data']" id-xpath="link/text()" indent=yes


## XML files from XHTML directory listing by Apache web server

Download all the TEI XML files from subfolders of http://vmcp.conaltuohy.com/tei/ and save only the documents which do not contain a `tei:date` element with a `when` attribute.

java -jar /usr/src/APIHarvester/dist/apiharvester.jar directory="undated" url="http://vmcp.conaltuohy.com/tei/" xmlns:tei="http://www.tei-c.org/ns/1.0" records-xpath="/tei:TEI[not(.//tei:date/@when)]" id-xpath="//tei:idno[@type='filename']" xmlns:html="http://www.w3.org/1999/xhtml" resumption-xpath="//html:a/@href[not(starts-with(., '/'))]"
