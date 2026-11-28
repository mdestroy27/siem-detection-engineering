transportProtocol = "TCP"
AND InActiveList("internalSourceIPs")
AND InActiveList("internalDestinationIPs")
AND destinationPort IN (80, 23, 443, 21, 22, 25, 3389, 110, 445, 139, 143, 53, 135, 3306, 8080, 1723, 111, 995, 993, 5900)

Rule aggregation:
50 events within 1 minute
Aggregate identical sourceAddress and destinationAddress
Require at least 10 unique destinationPort values
