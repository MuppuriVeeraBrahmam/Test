CREATE OR ALTER SEMANTIC VIEW INSURANCE_DB.CORE.CUSTOMER_MODEL
  COMMENT = 'Customer dimension model for insurance customer analytics. Supports customer lookup by name and geographic segmentation by state.'
  AS SEMANTIC MODEL
    NAME = 'CUSTOMER_MODEL'
    DESCRIPTION = 'Customer dimension model for insurance customer analytics. Supports customer lookup by name and geographic segmentation by state.'
    TABLES = (
      INSURANCE_DB.CORE.DIM_CUSTOMER AS (
        PRIMARY KEY (CUSTOMER_ID)
        COLUMNS = (
          CUSTOMER_ID COMMENT 'Unique customer identifier',
          CUSTOMER_NAME COMMENT 'Full name of the insurance customer',
          STATE COMMENT 'US state where the customer is located'
        )
      )
    );