# Example usage of APIHarvester

## Trove
(NB the Trove API requires the use of a developer API key, here shown as `XXXXXXX`)

To harvest metadata about maps related to "Oceania":

java -jar apiharvester.jar directory="/home/ctuohy/Downloads/oceania-maps" retries=5 url="http://api.trove.nla.gov.au/result?q=oceania&zone=map&reclevel=full" records-xpath="/response/zone/records/*" id-xpath="@url" resumption-xpath="/response/zone/records/@next" url-suffix="&key=XXXXXXX"

