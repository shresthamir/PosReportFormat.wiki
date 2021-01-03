• Format downloadable from transaction form
• Format varies between transaction type & settings
• Required Columns:
        * ITEMCODE/BARCODE
              At least on of the column should be present. If both are present then item is selected on the basis of both fields. Else item is selected 
              on the basis of whichever is present
        * Quantity
        * BATCHNO
              Only if manual batch is enabled
        * EXPDATE & MFGDATE
              Only on Purchase/Opening if manual batch is enabled
        * MRP & WholesaleRate
              Only on Purchase/Opening if batch wise price is enabled
              Both are inclusive of VAT/STAX if applicable
• Optional Columns:
    If specified then Excel values will be used else default values will be used
        * WAREHOUSE
        * RATE
              If batch wise price is enabled then ignored in S-Rate transactions
        * UNIT
• Batch Enabled Scenario
        * On Purchase if BATCHNO Specified is already in the system, then existing values are used instead of EXCEL Values
        * Alternate rate is calculated by Discount (New method) if batch wise price is enabled on S-Rate Vouchers
        * Imported Excel Files are archived in %appdata%/IMS/POS/Archives/{Transaction}/ directory
• Alternate Unit Scenario
        * Specified unit must exists for the product
        * Conversion factor is taken from system
        * RATE is specified for selected unit. Base conversion should be done during Import



