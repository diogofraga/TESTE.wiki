## Database Active Sessions

    SELECT last_call_et,username,blocking_session,sid,serial#,inst_id,sql_id,event FROM gv$session WHERE username IS NOT NULL AND status = 'ACTIVE' AND username NOT IN ('SYSTEM','DBSNMP','SYSMAN','ALERT');
    ALTER system KILL SESSION 'SID,SERIAL';
    SELECT blocking_session,username,machine,inst_id,sid,last_call_et,serial#,inst_id,sql_id,event FROM gv$session WHERE username IS NOT NULL AND status = 'ACTIVE' AND username NOT IN ('SYSTEM','DBSNMP','SYSMAN','ALERT','SYS');
    SELECT * FROM gv$session WHERE sid = 'SID';
    ALTER SYSTEM KILL SESSION 'SID,SERIAL,@2' IMMEDIATE;
    SELECT * from gv$active_session_history x where x.CLIENT_ID = '7020000212543;13233;8' order by 3 desc;
    SELECT * FROM gv$sqlarea WHERE sql_id='dn848z20hnnpg';
    SELECT * FROM table(dbms_xplan.display_cursor('9q0z0mcavjmgn',null,'OUTLINE'));-- ver o que esta a fazer e o tempo
    SELECT 'analyze table '||owner||'.'||table_name||' compute statistics FOR TABLE FOR ALL indexes FOR ALL indexed COLUMNS;',d.* FROM dba_tables d WHERE owner='ALERT' ORDER BY table_name;
	ANALYZE TABLE alert.lab_tests_ea compute STATISTICS FOR TABLE FOR ALL indexes FOR ALL indexed COLUMNS;
	ANALYZE TABLE alert.analysis compute STATISTICS FOR TABLE FOR ALL indexes FOR ALL indexed COLUMNS;
	ANALYZE TABLE alert.analysis_req compute STATISTICS FOR TABLE FOR ALL indexes FOR ALL indexed COLUMNS;
	ANALYZE TABLE alert.analysis_req_det compute STATISTICS FOR TABLE FOR ALL indexes FOR ALL indexed COLUMNS;
	ANALYZE TABLE alert.exam compute STATISTICS FOR TABLE FOR ALL indexes FOR ALL indexed COLUMNS;
	ANALYZE TABLE alert.exam_req compute STATISTICS FOR TABLE FOR ALL indexes FOR ALL indexed COLUMNS;
	ANALYZE TABLE alert.exam_req_det compute STATISTICS FOR TABLE FOR ALL indexes FOR ALL indexed COLUMNS;
	ANALYZE TABLE alert.documentation compute STATISTICS FOR TABLE FOR ALL indexes FOR ALL indexed COLUMNS;
	ANALYZE TABLE alert.doc_component compute STATISTICS FOR TABLE FOR ALL indexes FOR ALL indexed COLUMNS;
	ANALYZE TABLE alert.doc_element compute STATISTICS FOR TABLE FOR ALL indexes FOR ALL indexed COLUMNS;
	ANALYZE TABLE alert.doc_element_crit compute STATISTICS FOR TABLE FOR ALL indexes FOR ALL indexed COLUMNS;
	ANALYZE TABLE alert.epis_documentation compute STATISTICS FOR TABLE FOR ALL indexes FOR ALL indexed COLUMNS;
	ANALYZE TABLE alert.epis_documentation_det compute STATISTICS FOR TABLE FOR ALL indexes FOR ALL indexed COLUMNS;
	ANALYZE TABLE alert.epis_anamnesis compute STATISTICS FOR TABLE FOR ALL indexes FOR ALL indexed COLUMNS;
	ANALYZE TABLE alert.epis_info compute STATISTICS FOR TABLE FOR ALL indexes FOR ALL indexed COLUMNS;
	ANALYZE TABLE alert.epis_prof_resp compute STATISTICS FOR TABLE FOR ALL indexes FOR ALL indexed COLUMNS;
	ANALYZE table alert.grid_task_lab compute STATISTICS for table for all indexes for all indexed columns;
	ANALYZE table alert.analysis_result compute STATISTICS for table for all indexes for all indexed columns;
	ANALYZE table alert.analysis_result_par compute STATISTICS for table for all indexes for all indexed columns;
	ANALYZE table alert.exams_ea  compute STATISTICS for table for all indexes for all indexed columns;
	ANALYZE table alert.episode compute STATISTICS for table for all indexes for all indexed columns;
	ANALYZE table alert.epis_diagnosis compute STATISTICS for table for all indexes for all indexed columns;
	ANALYZE table alert.prescription_pharm compute STATISTICS for table for all indexes for all indexed columns;
	ANALYZE table alert.epis_triage compute STATISTICS for table for all indexes for all indexed columns;