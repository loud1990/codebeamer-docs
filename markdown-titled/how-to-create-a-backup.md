# How to Create a Backup

_Source HTML: 11646176.html_

How to Create a Backup

[TABLE]

[TABLE]

How to create backups

You can create a clone of you volume with the following command:

``` Preformatted
docker run --rm -v codebeamer-db-data:/vol -w /vol alpine tar -c . > codebeamer-db-data.tar

docker run --rm -v codebeamer-app-repository-docs:/vol -w /vol alpine tar -c . > codebeamer-app-repository-docs.tar

docker run --rm -v codebeamer-app-repository-search:/vol -w /vol alpine tar -c . > codebeamer-app-repository-search.tar

docker run --rm -v codebeamer-app-logs:/vol -w /vol alpine tar -c . > codebeamer-app-logs.tar
```

How to restore backups

You can restore these backups with the following commands:

``` Preformatted
docker volume rm codebeamer-db-data

docker volume create codebeamer-db-data

docker run --rm -v codebeamer-db-data:/vol -w /vol -i alpine tar -x < codebeamer-db-data.tar
```

[TABLE]

Was this helpful?
