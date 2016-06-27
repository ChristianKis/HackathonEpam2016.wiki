Fix commentek regexei

Commit gyakoriság

Bele illik-e a commit a user **time** range-ébe

Bele illik-e a commit a user **date** range-ébe

Comment formátum többnyire: 

**Azonosító;comment;testcomment**

Azonosító tartalmaz-e task/swat id-t

* numbers only -> SWAT
* TFS-1234 -> TFS task
* new, edit, update, cleanup, rollback, build, integrate ...

rollback esetén megkeresni az eredetit

commit formula

test comment == username