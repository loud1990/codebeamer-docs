# Amazon RDS: Tips for Using RDS Database with Codebeamer

_Source HTML: 1399302.html_

Amazon RDS: Tips for Using RDS Database with Codebeamer

The experiences learned from migrating data to Amazon RDS's mysql is:

â€¢ Amazon RDS does not grant SUPER permission, and a special log_bin_trust_function_creators=1 mysql parameter must be set to allow stored procedures: [http://stackoverflow.com/questions/11601692/mysql-amazon-rds-error-you-do-not-have-super-priviledges](http://stackoverflow.com/questions/11601692/mysql-amazon-rds-error-you-do-not-have-super-priviledges)![](../../codebeamer/images/out_336.png)

â€¢ Before loading the MySQL dump it is important to increase max_allowed_packed otherwise the import may fail with connection timeouts.

â€¢ The mysql dump must not contain DEFINER clauses, because the RDS does not grant SUPER permission to the db-users. This is the error appears while importing the dump:

``` Preformatted_1
ERROR 1227 (42000) at line 13324: Access denied; you need (at least one of) the SUPER privilege(s) for this operation
```

This must be fixed by removing these from the mysql dump file before starting the import. [See how](http://stackoverflow.com/questions/9446783/remove-definer-clause-from-mysql-dumps)![](../../codebeamer/images/out_336.png).. This command removes the DEFINER's from the dump file, use the fixed.dump for importing.

``` Preformatted
sed -e 's/DEFINER=[^ ]* / /' < mysql-codebeamer.dump > fixed.dump
```

â€¢ Finally I've added following custom parameters to RDS's MySQL server:

[TABLE]

Was this helpful?
