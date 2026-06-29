REPORT zabap_new_syntaxes
       NO STANDARD PAGE HEADING LINE-SIZE 255.

*** New Syntaxes ABAP 7.4+ **
* 1. Inline table declaration
* 2. Delete Adjacent Duplicates
* 3. LINES
* 4. Inline Structure declaration
* 5. STRLEN
* 6. VALUE + FOR + LET + COND
* 7. VALUE
* 8. LINE_EXISTS
* 9. CORRESPONDING
* 10.CONV
* 11.SWITCH + STEP 1 TO 10
* 12.FROM <Index> STEP -1
* 13.STEP 2 TO 10
* 14.REDUCE
* 15.FILTER
* 16.CASE in Select query
* 17.Concatenation - &
* 18.TO_UPPER
* 19.TO_LOWER
* 20.CONDENSE
* 21.Replace / Replace All
* 22.CONTAINS (FIND)
* 23.REVERSE
* 24.SPLIT

* Declaration
TYPES: BEGIN OF lty_vbeln,
         vbeln TYPE vbap-vbeln,
         posnr TYPE vbap-posnr,
       END OF lty_vbeln,
       BEGIN OF lty_vbap,
         vbeln      TYPE vbap-vbeln,
         posnr      TYPE vbap-posnr,
         matnr      TYPE vbap-matnr,
         kwmeng     TYPE vbap-kwmeng,
         netwr      TYPE vbap-netwr,
         price_cat  TYPE string,
         qty_bucket TYPE string,
       END OF lty_vbap,
       tt_vbeln TYPE SORTED TABLE OF lty_vbeln WITH UNIQUE KEY vbeln.

DATA: lt_vbap_filter TYPE SORTED TABLE OF lty_vbeln WITH UNIQUE KEY vbeln posnr,
      lt_vbap_new    TYPE STANDARD TABLE OF lty_vbap WITH EMPTY KEY.

* Get Data
SELECT vbeln, posnr,
              matnr,
              kwmeng,
              netwr,
              CASE
                WHEN netwr > 10000 THEN 'HIGH'
                WHEN netwr BETWEEN 5000 AND 10000 THEN 'MEDIUM'
                ELSE 'LOW'
              END AS price_cat                      "16. Case in Select
  FROM vbap
  UP TO 5000 ROWS
*---------------------------------------------------------------------*
* 1. Inline Table declaration - TABLE @DATA()
*---------------------------------------------------------------------*
  INTO TABLE @DATA(lt_vbap).

IF sy-subrc IS INITIAL.
  WRITE:/ 'No. of Records: ', lines( lt_vbap ).

*---------------------------------------------------------------------*
* 2. Delete Duplicates - DISCARDING DUPLICATES
*    This is the new alternative introduced by SAP to delete the
*    adjacent records from an internal table.
*---------------------------------------------------------------------*
  DATA(lt_vbap_tmp) = CORRESPONDING tt_vbeln( lt_vbap DISCARDING DUPLICATES ).

* for deletion of duplicates we can use FOR + GROUP BY as well

*---------------------------------------------------------------------*
* 3. No. of records in Internal table - LINES
*    LINES is used for the no. of records in an internal table.
*---------------------------------------------------------------------*
  WRITE:/ 'No. of Records after deleting duplicates: ', lines( lt_vbap_tmp ).

  IF lines( lt_vbap ) IS NOT INITIAL.
*---------------------------------------------------------------------*
* 4. Inline Structure declaration
*---------------------------------------------------------------------*
    DATA(ls_vbapd) = VALUE #( lt_vbap[ lines( lt_vbap ) ] OPTIONAL ).
  ENDIF.

  WRITE:/ 'Inline Structure declaration data:', sy-vline,
          ls_vbapd-vbeln, sy-vline, ls_vbapd-posnr, sy-vline.

*---------------------------------------------------------------------*
* 5. String Length - STRLEN
*    STRLEN operator is to calculate the length of the string.
*---------------------------------------------------------------------*
  DATA(lv_length) = strlen( ls_vbapd-vbeln ).

  WRITE:/ 'String Length:', lv_length.

*---------------------------------------------------------------------*
* 6. VALUE + FOR + LET + COND
*    FOR loop has been used which works faster than old LOOP syntax.
*    LET is used to fill the field value which will act like a local
*    variable inside the loop.
*    COND is used to make use conditioning. It acts like a IF..ENDIF.
*    We can use >, <, >=, <= or any other operator.
*---------------------------------------------------------------------*
  lt_vbap_new = VALUE #(
    FOR ls_vbap IN lt_vbap
    LET lv_bucket = COND string(
                      WHEN ls_vbap-kwmeng > 100 THEN 'BULK'
                      WHEN ls_vbap-kwmeng > 50  THEN 'MEDIUM'
                      ELSE 'SMALL' )
    IN
    ( VALUE lty_vbap(
        vbeln      = ls_vbap-vbeln
        posnr      = ls_vbap-posnr
        matnr      = ls_vbap-matnr
        kwmeng     = ls_vbap-kwmeng
        netwr      = ls_vbap-netwr
        price_cat  = ls_vbap-price_cat
        qty_bucket = lv_bucket
      )
    )
  ).

*---------------------------------------------------------------------*
* 7. VALUE operator - VALUE
*    This acts like a constructor to convert/declare etc. the value
*---------------------------------------------------------------------*
  DATA(ls_data) = VALUE lty_vbap( ).

*---------------------------------------------------------------------*
* 8. Line Exists operator - LINE_EXISTS()
*    This is to check if record exist or not
*---------------------------------------------------------------------*
  IF line_exists( lt_vbap[ 1 ] ).
*---------------------------------------------------------------------*
* 9. Corresponding operator - CORRESPONDING
*    This is to pass the corresponding values of the field
*---------------------------------------------------------------------*
    ls_data = CORRESPONDING #( lt_vbap[ 1 ] ).
    WRITE:/ 'Values with CORRESPONDING: ', ls_data-vbeln, ls_data-posnr.
  ENDIF.

*---------------------------------------------------------------------*
* 10. Conv operator - CONV
*     This is to convert the value to respective data element
*---------------------------------------------------------------------*
  DATA(lv_string) = CONV string( '10' ).
  WRITE:/ 'Converted value to String: ', lv_string.
  DATA(lv_int) = CONV i( '10' ).
  WRITE:/ 'Converted value to Integer: ', lv_int.
  DATA(lv_char) = CONV char2( '10' ).
  WRITE:/ 'Converted value to Character: ', lv_char.


*---------------------------------------------------------------------*
* 11. SWITCH operator - SWITCH + STEP 1 TO 10
*     This is used to make use of conditioning. SWITCH is same as CASE.
*     This will check only for '=' operator.
*     And also used to STEP UP the records by 1
*---------------------------------------------------------------------*
  LOOP AT lt_vbap ASSIGNING FIELD-SYMBOL(<lfs_vbap>) STEP 1 TO 10.

    DATA(lv_desc) = SWITCH string( <lfs_vbap>-price_cat
      WHEN 'HIGH'   THEN 'Premium'
      WHEN 'MEDIUM' THEN 'Standard'
      ELSE 'Basic'
    ).

    WRITE:/ 'Value using SWITCH: ', lv_desc.

  ENDLOOP.
*---------------------------------------------------------------------*
* 12. FROM <Index> STEP -1
*     This is used to STEP DOWN the records by 1 step
*---------------------------------------------------------------------*
  LOOP AT lt_vbap ASSIGNING <lfs_vbap> FROM 100 STEP -1 WHERE posnr = '000130'.
    WRITE:/ 'STEP -1 WHERE posnr = 130 in Loop: ', <lfs_vbap>-vbeln, <lfs_vbap>-posnr.
  ENDLOOP.

*---------------------------------------------------------------------*
* 13. STEP 2 TO 10
*     This is used to STEP UP the records by 2
*---------------------------------------------------------------------*
  LOOP AT lt_vbap ASSIGNING <lfs_vbap> STEP 2 TO 10.
    WRITE:/ 'STEP 2 TO 10 in Loop: ', <lfs_vbap>-vbeln, <lfs_vbap>-posnr.
  ENDLOOP.

*---------------------------------------------------------------------*
* 14. REDUCE
*     This is used to aggregate the values or count the records
*---------------------------------------------------------------------*
  DATA(lv_total_netwr) = REDUCE netwr(
                                      INIT sum = 0
                                      FOR ls_dt IN lt_vbap
                                      NEXT sum = sum + ls_dt-netwr
                                       ).
  WRITE:/ 'REDUCE (SUM): ', lv_total_netwr.

  DATA(lv_count) = REDUCE netwr(
                                INIT cnt = 0
                                FOR ls_dt IN lt_vbap
                                WHERE ( posnr = '000130' )
                                NEXT cnt = cnt + 1
                                 ).
  WRITE:/ 'REDUCE (Count): ', lv_count.

*---------------------------------------------------------------------*
* 15. FILTER
*     This is used to filter out the data. This is the alternative for
*     DELETE.
* Limitations -
* i.   Key must be full
* ii.  USING KEY works only if you declare an internal table with
*      WITH NON-UNIQUE SORTED KEY <FIELD> COMPONENTS <FIELD>
* iii. It works best on SORTED and HASHED tables
* iv.  Can't filter the same table. eg. lt_filter = FILTER #( lt_filter ... )
* v.   It does not remove the duplicates automatically.
*---------------------------------------------------------------------*
  lt_vbap_filter = CORRESPONDING #( lt_vbap ).
  DATA(lt_filtered) = FILTER #( lt_vbap_filter WHERE vbeln = '0100001134'
                                                 AND posnr > CONV posnr( '000010' ) ).
  WRITE:/ 'FILTER: ', lines( lt_filtered ).

ENDIF.

*---------------------------------------------------------------------*
* 17. CONCATENATION - &
*     This concatenate the values
*---------------------------------------------------------------------*
DATA(lv_concat) = |{ 'FirstName' } | & |{ 'LastName' }|.
WRITE:/ 'Concatenation: ', lv_concat.

*---------------------------------------------------------------------*
* 18. TO_UPPER
*     This converts the text in upper case.
*---------------------------------------------------------------------*

WRITE:/ 'Upper Case: ', to_upper( 'upper case' ).

*---------------------------------------------------------------------*
* 19. TO_LOWER
*     This converts the text in lower case.
*---------------------------------------------------------------------*
WRITE:/ 'Lower Case: ', to_lower( 'LOWER CASE' ).

*---------------------------------------------------------------------*
* 20. CONDENSE
*     This removed the extra spaces
*---------------------------------------------------------------------*

DATA(lv_cond) = condense( 'First_Name     Middle_Name           Last_Name' ).
WRITE:/ 'Condense: ', lv_cond.

*---------------------------------------------------------------------*
* 21. REPLACE / REPLACE ALL (occ = 0)
*     This replaces the string value with another string
*---------------------------------------------------------------------*
DATA(lv_replace) = replace( val = lv_cond sub = 'Name' with = 'N' occ = 0 ).
WRITE:/ 'Replace: ', lv_replace.

*---------------------------------------------------------------------*
* 22. CONTAINS
*     This operator is alternative of FIND.
*---------------------------------------------------------------------*
IF contains( val = lv_cond sub = 'Last' ).
  WRITE:/ 'Contains: ', 'Last'.
ENDIF.

*---------------------------------------------------------------------*
* 23. REVERSE
*     This operator reverse the string value.
*---------------------------------------------------------------------*
WRITE:/ 'Reverse: ', reverse( val = 'Test' ).

*---------------------------------------------------------------------*
* 24. SPLIT
*     This is used to split the string into table.
*---------------------------------------------------------------------*
DATA(lt_values) = VALUE string_table( ).
SPLIT lv_cond AT '' INTO TABLE lt_values.

LOOP AT lt_values ASSIGNING FIELD-SYMBOL(<lfs_val>).
  WRITE:/ 'Split value: ', <lfs_val>.
ENDLOOP.
