# Example usage of APIHarvester

## Trove API
(NB the Trove API requires the use of a developer API key, here shown as `XXXXXXX`)

To harvest metadata about maps related to "Oceania":

java -jar apiharvester.jar directory="/home/ctuohy/Downloads/oceania-maps" retries=5 url="http://api.trove.nla.gov.au/result?q=oceania&zone=map&reclevel=full" records-xpath="/response/zone/records/*" id-xpath="@url" resumption-xpath="/response/zone/records/@next" url-suffix="&key=XXXXXXX"

## XML Sitemap from APO.org

To harvest individual `url` records from an XML Sitemap.

java -jar dist/apiharvester.jar directory="/tmp/apo" url="http://apo.org.au/sitemap.xml" records-xpath="/s:urlset/s:url" id-xpath="s:loc" resumption-xpath="/s:sitemapindex/s:sitemap/s:loc/text()" xmlns:s="http://www.sitemaps.org/schemas/sitemap/0.9" retries=0

## Library of Congress OAI-PMH provider

To harvest "Sheet Music" set in oai_dc format:
java -jar dist/apiharvester.jar directory=/tmp/oai-pmh retries=0 xmlns:oai="http://www.openarchives.org/OAI/2.0/" url="https://memory.loc.gov/cgi-bin/oai2_0?verb=ListRecords&metadataPrefix=oai_dc&set=musdibib" records-xpath="/oai:OAI-PMH/oai:ListRecords/oai:record/oai:metadata/*" id-xpath="../../oai:record/oai:header



/oai:identifier" resumption-xpath="concat(substring('oai2_0?verb=ListRecords&resumptionToken=', 1, string-length('oai2_0?verb=ListRecords&resumptionToken=') * count(/oai:OAI-PMH/oai:ListRecords/oai:resumptionToken/text())), /oai:OAI-PMH/oai:ListRecords/oai:resumptionToken)" indent=yes

NB the `resumption-xpath` parameter returns a zero-length string in the event that the `oai:resumptionToken` element is empty; this terminates the harvest.

## XMLFiles.com example

Harvest 26 records from the single file http://www.xmlfiles.com/examples/cd_catalog.xml

java -jar dist/apiharvester.jar directory="cd" url="http://www.xmlfiles.com/examples/cd_catalog.xml" records-xpath="/CATALOG/CD" id-xpath="concat(TITLE, '_', ARTIST)"