SELECT
	b.name,
	a.row_count
FROM
	sys.dm_db_partition_stats a,
	sys.objects b
WHERE
	a.object_id = b.object_id
AND a.index_id <= 1
AND b.type = 'U'
ORDER BY a.row_count DESC