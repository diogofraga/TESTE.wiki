This is a page with a script. I'll try and create a code block and search our wiki for it.
 

 /*SESSÕES ACTIVAS NA BASE DE DADOS*/
`SELECT last_call_et,username,blocking_session,sid,serial#,inst_id,sql_id,event FROM gv$session WHERE username IS NOT NULL AND status = 'ACTIVE' AND username NOT IN ('SYSTEM','DBSNMP','SYSMAN','ALERT');`

`ALTER system KILL SESSION 'SID,SERIAL';`

`SELECT blocking_session,username,machine,inst_id,sid,last_call_et,serial#,inst_id,sql_id,event FROM gv$session WHERE username IS NOT NULL AND status = 'ACTIVE' AND username NOT IN ('SYSTEM','DBSNMP','SYSMAN','ALERT','SYS');`

`SELECT * FROM gv$session WHERE sid = 'SID';`

`ALTER SYSTEM KILL SESSION 'SID,SERIAL,@2' IMMEDIATE;`

`select * from gv$active_session_history x where x.CLIENT_ID = '7020000212543;13233;8' order by 3 desc;`
`SELECT * FROM gv$sqlarea WHERE sql_id='dn848z20hnnpg';`

`SELECT * FROM table(dbms_xplan.display_cursor('9q0z0mcavjmgn',null,'OUTLINE'));-- ver o que esta a fazer e o tempo`

`SELECT 'analyze table '||owner||'.'||table_name||' compute statistics FOR TABLE FOR ALL indexes FOR ALL indexed COLUMNS;',d.* FROM dba_tables d WHERE owner='ALERT' ORDER BY table_name;`