addtitle NR:

```
rule "Primo VE - addtitle 246"
# OTB regel aangepast zoals in BO (lds02)
	when
		MARC is "246"."a" AND
		MARC."940"."a" equals "collection_guide"
	then
		create pnx."display"."addtitle" with MARC."246"."a"
end

rule "Primo VE - addtitle 246_2"
# OTB regel aangepast zoals in BO (lds04)
	when
		MARC."246" has any "a,b" AND
		MARC."956"."a" equals "Photographs."
	then
		create pnx."display"."addtitle" with MARC."246" sub without sort "a,b"
end
```