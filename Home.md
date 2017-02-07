Welcome to the wellbook wiki!

------------------------------------------------------------------------
Install Deps
------------------------------------------------------------------------
yum install epel-release
yum groupinstall -y 'development tools'

sudo yum install -y python-devel libxslt-devel blas-devel lapack-devel gcc-gfortran

-----------------------------------------------------------------------------
Python needs to be 2.7
-------------------------------------------------------------------------

wget https://www.python.org/ftp/python/2.7.12/Python-2.7.12.tgz

yum install python-pip
pip install virtualenv

------------------------------------------------------------------------
Build Portable Virtual Env ( this is packaged & distributed with MR jobs ) 
------------------------------------------------------------------------
virtualenv ~/wellbook/pyenv
sudo cp las.py /usr/lib64/python2.7/site-packages
sudo cp recordhelper.py /usr/lib64/python2.7/site-packages

------------------------------------------------------------------------
Install Mahout
------------------------------------------------------------------------
yum install mahout
sudo ln -sfn /usr/hdp/2.4.2.0-258/mahout /usr/hdp/current/mahout-client


#test Mahout
mahout seqdirectory -i wellbook/las_raw -o wellbook/las_seq -prefix __key -ow

mahout seqdirectory -i wellbook/production_raw -o wellbook/production_seq -prefix __key -ow

------------------------------------------------------------------------
Install Maven
------------------------------------------------------------------------
cd /tmp
wget http://www-eu.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
tar -xf apache-maven-3.3.9-bin.tar.gz
mv apache-maven-3.3.9 /usr/share/maven

------------------------------------------------------------------------
TEST
------------------------------------------------------------------------

Check python scripts
---

cat ~/las_raw/17810-CBL.las | python2.7 las_readings.py filename,file_no,log_name,step_type,step,mnemonic,uom,reading las

cat /datadisks/disk9/production/production_2 | python2.7 ~/wellbook/etl/hive/production.py file_no,perfs,spacing,total_depth,pool,date,days,bbls_oil,runs,bbls_water,mcd_prod,mcf_sold,vent_flare


Check Hive & Sequence Files

! Remember that the scripts are setup to execute within the pyenv 
---
!connect jdbc:hive2://<server-ip>:10000/default

drop table if exists stage;
create external table stage(filename string, text string)
stored as inputformat 'com.github.randerzander.SequenceFileKeyValueInputFormat'
outputformat 'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
location '/user/hdfs/wellbook/las_seq';

select transform(filename, text) using 'python2.7 las_metadata.py' from stage;

select transform(filename, text) using 'python2.7 las_metadata.py' as error,filename,file_no,log_name,block,mnemonic,uom,description


hive -f ~/wellbook/ddl/log_metadata.ddl

hive -f wellbook/etl/job.hql -hiveconf SCRIPT=production.py -hiveconf COLUMNS=file_no,perfs,spacing,total_depth,pool,caldate,days,bbls_oil,runs,bbls_water,mcd_prod,mcf_sold,vent_flare -hiveconf SOURCE=/user/cluster-admin/wellbook/production_seq -hiveconf TARGET=production