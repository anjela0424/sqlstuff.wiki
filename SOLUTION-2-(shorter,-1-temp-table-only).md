SELECT *, CASE WHEN productListName IN ('(not set)','undefined') THEN (SELECT TOP 1 productListName FROM mytable WHERE hitNumber < t.hitNumber ORDER BY hitNumber DESC) ELSE productListName END as grouping 
INTO #temp1 
FROM mytable t 
ORDER BY sessionid, hitNumber ASC;

SELECT sessionid, productlistname, productSKU, hitNumber, action_type, product_add_to_cart, 
CASE WHEN LEAD(productListName) OVER (PARTITION BY sessionid, productSKU ORDER BY hitNumber ASC) IN ('(not set)','undefined') 
THEN SUM(product_add_to_cart) OVER (PARTITION BY sessionid, productSKU, grouping ORDER BY hitNumber DESC) 
ELSE SUM(product_add_to_cart) END AS product_add_to_cart_updated_2 
FROM #temp1 
GROUP BY sessionid, productlistname, productSKU, hitNumber, action_type, product_add_to_cart, grouping 
ORDER BY sessionid, hitNumber ASC;

DROP TABLE #temp1;