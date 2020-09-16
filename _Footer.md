/*==============================================================*/
/* Table: tp_ba_submit_check_process                            */
/*==============================================================*/
create table tp_ba_submit_check_process
(
   id                   int primary key auto_increment,
   report_code          varchar(50),//报表编码
   node            varchar(32),//审核节点
   task_status          char,//任务状态；0：未开始，1：进行中，2：已完成
   dispose_user_code    varchar(50),//处理人编码
   end_time             datetime,//任务结束时间
   is_timeout           char,//是否超时；1：未超时，2：已超时
   submit_code          varchar(32),//报送编码
   create_time           datetime,//任务开始时间
   submit_report        varchar(100),//报送单位
   update_time	datetime,//更新时间
   submit_status	char,//报送状态；0：通过，1：未通过
   del_flag		char//0：未删除，1：删除
);

/*==============================================================*/
/* Table: tp_ba_submit_node                                     */
/*==============================================================*/
create table tp_ba_submit_node
(
   id                   int primary key auto_increment,
   report_code          varchar(32),//报表编码
   node                 varchar(32),//审核节点
   node_status          varchar(32),//节点状态
   number               int,//节点处理人数
   submit_cod           varchar(32),//报送编码
   create_time          datetime,//创建时间
   del_flag		char,//0：未删除，1：删除
   update_time          datetime//更新时间
);

/*==============================================================*/
/* Table: tp_ba_submit_unit                                     */
/*==============================================================*/
create table tp_ba_submit_unit
(
   id                   int primary key auto_increment,
   report_code          varchar(32),//报表编码
   submit_unit          varchar(100),//报送单位
   node_number          int,//节点个数
   process_status       varchar(32),//流程状态
   del_flag		char,//0：未删除，1：删除
   submit_code          varchar(32)//报送编码
);


/*==============================================================*/
/* Table: tp_ba_submit_check_log                                */
/*==============================================================*/
create table tp_ba_submit_check_log
(
   id                   int primary key auto_increment,
   report_code          varchar(32),//报表编码
   submit_code          varchar(32),//报送编码
   dispose_user_code    varchar(32),//处理人编码
   dispose_user         varchar(100),//处理人
   update_time          datetime,//更新时间
   results              varchar(32),//处理结果；（已完成，退回，不通过）
   node                 varchar(32),//处理节点
   describe        varchar(300),//描述
   report_unit          varchar(100),//报送单位
   del_flag		char,//0：未删除，1：删除
   create_time          datetime//创建时间
);