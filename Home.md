         面试人员技能要求
1.熟悉SQLServer、MySql、Oracle、GaussDB等数据库语言开发经验。
   要求能利用数据库SQL语言进行数据统计分析。
2.运维技能：熟悉Linux系统，会写shell脚本
3. 熟悉利用报表工具( 例如: JasperReport , Jexcel , BI  ) 开发报表
笔试部分
一.数据库SQL语言基础题(50分)
1.选出3种正确Oracle数据类型(5分)
A.VARCHAR2  B. NUMBER  C.DATE  D.NVARCHAR  E.DECIMAL

请作答：**ABDE**

2.以下学生信息表，表名(t_student) , 现在要求显示每个学生学号(id)、名字(name) 信息 , 
  请写出SQL (5分)


请作答：
**Select id,name**
**From t_student;**


3.以下学生信息表，表名(t_student)  , 现在要求去重复显示一个名字(name) 信息, 
请写出SQL (5分)

请作答：
**第一种**
**Select distinct name**
**From t_student;**
**第二种**
**Select name**
**From t_student**
**Group by;**


4. 以下学生信息表，表名(t_student) , 现在要求显示学生Thomas的学生学号(id)、名字(name)  信息 , 请提供SQL  (5分)

请作答：
**Select id,name**
**From t_student**
**Where name=”Thomas”;**

5. 以下两张学生信息表 , 现在要求合并显示两张表的学生学号(id)、名字(name) 信息 , 
  请写出SQL  (10分)

表名 t_student_1

表名 t_student_2

请作答：
**Select id,name from t_student_1**
**Union all**
**Select id,name from t_student_2;**


6. 以下两张学生信息表 , 现在要求把表名 t_student_1信息保存到表名 t_student_2 ,
  请写出SQL  (10分)

表名 t_student_1

表名 t_student_2

请作答：
**insert into table t_student_2 **
**Select id,name**
**From t_student_1;**

7. 请根据以下内容写出SQL(10分)
有以下学生表和成绩表，现在要求显示每个学生的学号、名字、总分。
表名 t_student
表名 t_score

请作答：
**Select**
**T1.id,t1.name,t2.sum_score**
**from**
**(Select id,name from t_score)t1**
**Left jion**
**(Select student_id,sum(score) as sum_score from t_score group by student_id)t2**
**On t1.id=t2.id;**

二.SQL数据分析题(50分)
以下存储过程 (Procedure)  PACK_WRK_TXN_TUITION 是统计城市大学交学费交易记录信息 , 取数是通过 JNL(交易表)  , CUR(汇率表)  ,  TEL(柜员信息) 表关联取数 , 
请填写补充 (补充1) , (补充2) , (补充3 ),(补充4),(补充5)  SQL 代码


(补充1)  10分  :  
用SQ实现: 显示 JNL表 的 CRAMOUNT(入账金额) ,  金额显示两位小数
 ** Round(JNL.CRAMOUNT,2)**

(补充2)  10分  :
用SQ实现:
当 JNL表 的 CMEDID(账户)字段是值 '01190000001'  显示  'HKD'
当 JNL表 的 CMEDID(账户)字段是值 '01190000002'  显示  'MOP'

**CASE WHEN JNL.CMEDID='01190000001'  THEN  'HKD'**
**WHEN JNL.CMEDID='01190000002'  THEN  'MOP'**
**END **


(补充3 )  10分  :
用SQ实现: JNL表 关联 TEL(柜员信息) 表 , 只取TELLERNO(柜员) 是 156
**INNER JION**

(补充4)  10分  :
用SQ实现: 同时判断只取 JNL表的CMEDID(账户) 是 '01190000001' 或 '01190000002' 值数据
**AND JNL.CMEDID IN('01190000001','01190000002')**

(补充5)  10分  : 
用SQ实现: 
同时判断只取 JNL表的cramount(贷款金额) 大余0 或 JNL表的 dramount(借方金额) 大余 0 的交易数据
**AND (JNL.CRAMOUNT>0 OR JNL.DRAMOUNT>0)**


create or replace
package body  PACK_WRK_TXN_TUITION  is
PROCEDURE PROC_MAIN(P_I_DATE    IN VARCHAR2,
                      P_I_BATCH   IN VARCHAR2,
                      P_O_SUCCEED OUT VARCHAR2) IS

  BEGIN
  
--#######################
-- ID:1  城市大学缴费交易  #
--#######################

INSERT INTO WRK_TXN_TUITION
SELECT
JNL.TELLERNO ,                     --交易柜员     
JNL.WORKTIME ,                    --交易时间
JNL.HXNO     refnum ,             --报文业务编号(汇款) 
JNL.WORKDATE  msgdate ,           --业务登记日期
JNL.WORKDATE  workdate ,          --工作日期
CUR.currsmbl  currtype ,            --入账交易币种
填写 (补充1)        amt ,                 --入账金额(金额显示两位小数)  
JNL.CMEDID     rac ,                 --收款帐号 
JNL.CROTACTN   in_acname ,        --收款户名
JNL.DROTACTN  out_acname ,        --付款户名称
JNL.NOTES  notes ,                 --附言
JNL.BRNO ,                        --交易网点
JNL.SYSBSNO sysno ,                 --交易系统编号
JNL.DMEDID  DMEDID ,              --扣账户账户
JNL.trxcode        ,                --交易代码

填写 (补充2)  ACCCY                    --账户币种  



FROM   JNL
......  填写 (补充3 )
(
Select  TELLERNO , TELNAME  
from  TEL 
WHERE TELLERNO = 156
)  TELINFO  on  JNL.TELLERNO =  TELINFO.TELLERNO
left  join  CUR  on CUR.CURRTYPE = JNL.CRCURTYP  
where  datadate = P_I_DATE 
 填写 (补充4)
AND  JNL.REVTRANF = 0  AND  JNL.opflag = 0  
 填写 (补充5)

;
COMMIT ;

END PROC_MAIN;
end PACK_WRK_TXN_TUITION ;


