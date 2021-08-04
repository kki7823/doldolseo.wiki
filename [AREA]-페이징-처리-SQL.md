SELECT * from(
SELECT rownum num, s.*
FROM SEOUL_AREA_TBL s WHERE sigungu = 23
)
WHERE num BETWEEN 1 AND 9