SELECT *, ROW_NUMBER() OVER (ORDER BY sessionid, hitNumber ASC) as rowNum,
CASE WHEN productListName IN ('(not set)','undefined') THEN NULL ELSE productListName END as newName

INTO #temp

FROM mytable
ORDER BY sessionid, hitNumber ASC;

SELECT  *, ISNULL(newName, (SELECT TOP 1 newName FROM #temp WHERE rowNum < t.rowNum AND newName IS NOT NULL ORDER BY rowNum DESC))  as grouping
INTO #temp2
FROM    #temp t

SELECT sessionid, productlistname, productSKU, hitNumber, action_type, product_add_to_cart,
CASE 
    WHEN LEAD(productListName) OVER (PARTITION BY sessionid, productSKU ORDER BY hitNumber ASC) IN ('(not set)','undefined')
    THEN SUM(product_add_to_cart) OVER (PARTITION BY sessionid, productSKU, grouping ORDER BY hitNumber DESC) 
    ELSE SUM(product_add_to_cart) END AS product_add_to_cart_updated_2
FROM #temp2
GROUP BY sessionid, productlistname, productSKU, hitNumber, action_type, product_add_to_cart, grouping
ORDER BY sessionid, hitNumber ASC;

DROP TABLE #temp;
DROP TABLE #temp2;
