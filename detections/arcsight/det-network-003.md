destinationPort IN (139, 445, 389, 636, 3268, 3269)
AND InActiveList("domainControllerIPs")

SMB alias: destinationPort IN (139, 445)
LDAP alias: destinationPort IN (389, 636, 3268, 3269)
Correlate one SMB and one LDAP alias by identical sourceAddress within 5 minutes
At least 10 matching events and 3 unique destinationAddress values
