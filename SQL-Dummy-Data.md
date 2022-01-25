CREATE TABLE mytable(
   sessionId       INTEGER  NOT NULL PRIMARY KEY 
  ,productListName VARCHAR(12) NOT NULL
  ,productSKU      INTEGER  NOT NULL
  ,hitNumber       INTEGER  NOT NULL
  ,action_type     INTEGER  NOT NULL
);
INSERT INTO mytable(sessionId,productListName,productSKU,hitNumber,action_type) VALUES (100,'product page',494799,1,2);
INSERT INTO mytable(sessionId,productListName,productSKU,hitNumber,action_type) VALUES (100,'product page',494799,7,2);
INSERT INTO mytable(sessionId,productListName,productSKU,hitNumber,action_type) VALUES (100,'(not set)',494799,26,3);
INSERT INTO mytable(sessionId,productListName,productSKU,hitNumber,action_type) VALUES (100,'(not set)',494799,41,4);
INSERT INTO mytable(sessionId,productListName,productSKU,hitNumber,action_type) VALUES (100,'search',494799,50,1);
INSERT INTO mytable(sessionId,productListName,productSKU,hitNumber,action_type) VALUES (100,'search',494799,51,2);
INSERT INTO mytable(sessionId,productListName,productSKU,hitNumber,action_type) VALUES (100,'(not set)',494799,57,3);
INSERT INTO mytable(sessionId,productListName,productSKU,hitNumber,action_type) VALUES (100,'(not set)',494799,61,5);
INSERT INTO mytable(sessionId,productListName,productSKU,hitNumber,action_type) VALUES (100,'(not set)',494799,64,5);
INSERT INTO mytable(sessionId,productListName,productSKU,hitNumber,action_type) VALUES (100,'(not set)',494799,67,5);
INSERT INTO mytable(sessionId,productListName,productSKU,hitNumber,action_type) VALUES (100,'(not set)',494799,73,5);
INSERT INTO mytable(sessionId,productListName,productSKU,hitNumber,action_type) VALUES (200,'search',494799,49,1);
INSERT INTO mytable(sessionId,productListName,productSKU,hitNumber,action_type) VALUES (200,'search',494799,50,2);
INSERT INTO mytable(sessionId,productListName,productSKU,hitNumber,action_type) VALUES (200,'(not set)',494799,58,3);
INSERT INTO mytable(sessionId,productListName,productSKU,hitNumber,action_type) VALUES (200,'(not set)',494799,62,3);
INSERT INTO mytable(sessionId,productListName,productSKU,hitNumber,action_type) VALUES (200,'(not set)',494799,65,4);
