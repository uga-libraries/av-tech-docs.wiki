The mediainfo XML will have already been generated as part of preparing an AIP for the Digital Preservation Master. The process is the same for both film and video.

_NOTES:_
* _You will need to use the path to the locally installed instance of SaxonHE as well as the local path to the ca-stylesheets._
* _The ca-stylesheet is hard-coded to include the currently-being-used DPHub share. If you fill up a share and move to the next one, you should update the stylesheet with the new share number._

1. Run a command to do an XSLT transformation on the original mediainfo XML to create the basis for the CA digital object XML that will be imported. This will create the PBCore Instantiation XML that is optimized for CA import.
```
for i in *.xml ; do java -cp /Applications/SaxonHE9-8-0-12J/saxon9he.jar net.sf.saxon.Transform -s:"$i" -xsl:/path/to/stylesheet/mediainfopbcorexml-to-caimportpbcorexml.xsl -o:/path/to/output-folder/${i%.xml}_ca.xml ; done
```
2. Remove xmnls attribute tags from the CA representation XML files.
```
for i in *_ca.xml ; do sed -i '' 's/ xmlns=\"\">/>/g' $i ; done
```

3. Import using the "New Pbcore Dig Object Import with ARCHive URI" importer in CA.
* The importer is currently set for all dig objects to be imported as internal only (0). For public access change ca_objects.access to 1.
