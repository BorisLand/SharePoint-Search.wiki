# Search Site Pages with same Property (Choice field):

```javascript
{searchTerms} Path:https://<tenant>.sharepoint.com/sites/<site> contentclass:STS_ListItem_WebPageLibrary {?{|RefinableString130:{Page.Auswahl}}} -UniqueID:{Page.UniqueId}
```

# Search Site Pages with same Property (Taxonomy field):
```javascript
{searchTerms} Path:https://<tenant>.sharepoint.com/sites/<site> contentclass:STS_ListItem_WebPageLibrary owstaxIdtaxWert:{Page.taxWert.Label} -UniqueID:{Page.UniqueId}
```

# Search Items by People Property (n : m):
```javascript
{searchTerms} Path:https://<tenant>.sharepoint.com/sites/<site> AND {?{|owstaxId<field>:{User.<property>}}} 
```