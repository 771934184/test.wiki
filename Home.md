报表报送模块新建的表
tp_ba_submit_task_file 附件上传
tp_ba_submit_back_record 任务退回
tp_account_management 台账管理的主表
tp_account_management_log 台账管理的日志表

tp_ba_reportname_to_company 报送单位和报表名称的映射表
tp_ba_reportname_to_company_child 报送单位和报表名称的映射表 子表

tp_ba_submit_configuration 报表报送的配置表

tp_ba_submit_task  任务表
tp_ba_submit_task_main 主任务表
tp_ba_submit_commission 委托表

create table tp_ba_submit_entrust
(
   id                   int,
   reprot_code          varchar(32),
   submit_code          varchar(32),
   dispose_user_code    varchar(32),
   dispose_user         varchar(100),
   trustee_user_code    varchar(32),
   trustee_user         varchar(100),
   start_time           datetime,
   end_time             datetime,
   status               varchar(32),
   del_flag             char,
   submit_nuit          varchar(100),
   role                 varchar(32)
);