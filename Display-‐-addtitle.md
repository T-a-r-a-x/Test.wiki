addtitle NR

```
# Laatste update: 20211013 ML (comments in rules)

rule "Primo VE - contents 505"
# MARC-tag 505$a, $g, $r, en $t, gescheiden door een spatie; voorlooptekst "Bevat: " of "bevat: " verwijderd
	when
        	MARC."505" has any "a,g,r,t"
	then
        	set TEMP"1" to MARC."505" subfields "a,g,r,t" delimited by " " remove substring using regex "^[bB]evat:[ ]?"
        	create pnx."display"."contents" with TEMP"1"
end

rule "Prima_Display - contents 880-505"
# OTB: MARC-tag 880 gelinked aan 505, zonder numerieke subvelden
	when
		MARC is "880" AND
		MARC."880"."6" match "505-.*"
	then
		create pnx."display"."contents" with MARC "880" excluding num subfields without sort
end
```