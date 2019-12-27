#!/bin/bash

#
# Parse the log file from atelieros android_logs to get sepolicy
# example:
#     log2sepolicy.sh ./log
#
cur_path=`echo $(cd "$(dirname "$0")"; pwd)`

logpath=$1

if [ -z "${logpath}" ]; then
    echo "Please input log direcoty. Example: $0 ./log"
    exit 0
fi

if [ ! -d ${logpath} ]; then
    echo "Log file [${logpath}] is not exist.Please check"
    exit 0
fi

if [ -d ${cur_path}/sepolicy ]; then
    rm -r ${cur_path}/sepolicy
fi

mkdir -p ${cur_path}/sepolicy

if [ -d ${cur_path}/tmp ]; then
    rm -r ${cur_path}/tmp
fi

mkdir -p ${cur_path}/tmp


grep -rns -E "avc: denied|avc:  denied" ${logpath} | awk -F "avc:  denied|avc: denied" '{print $2}' | sort -n | uniq | while read line
do
    for info in `echo $line`
    do
        echo $info | grep "scontext=" >> /dev/null 2>&1
        if [ $? == 0 ]; then
            scontext=`echo $info | awk -F= '{print $2}' | awk -F: '{print $3}'`
            continue
        fi
        echo $info | grep "tcontext=" >> /dev/null 2>&1
        if [ $? == 0 ]; then
            tcontext=`echo $info | awk -F= '{print $2}' | awk -F: '{print $3}'`
            continue
        fi
        echo $info | grep "tclass=" >> /dev/null 2>&1
        if [ $? == 0 ]; then
            tclass=`echo $info | awk -F= '{print $2}'`
            continue
        fi
    done
    permission=`echo $line | awk -F'{' '{print $2}' | awk -F'}' '{print $1}'`
    if [ "${scontext}" == "${tcontext}" ]; then
        tcontext="self"
    fi
    echo "allow ${scontext} ${tcontext}:${tclass} {${permission}};" | tee -a ${cur_path}/sepolicy/${scontext}.te
    echo "allow ${scontext} ${tcontext}:${tclass} {${permission}};${scontext};${scontext}.te;avc: denied${line}" | tee -a ${cur_path}/sepolicy/${scontext}.txt
done

for filename in `ls ${cur_path}/sepolicy`
do
    cat ${cur_path}/sepolicy/${filename} | sort -n | uniq >> ${cur_path}/tmp/${filename}
done

rm -r ${cur_path}/sepolicy

mv ${cur_path}/tmp ${cur_path}/sepolicy

for filename in `ls ${cur_path}/sepolicy/*.txt`
do
    echo "++++++ parsing ${filename##*/} ++++++"
    cat $filename | while read line
    do
        rule1=`echo $preline | awk -F\; '{print $1}'`
        rule2=`echo $line    | awk -F\; '{print $1}'`
        if [ "$rule1" != "$rule2" ]; then
            echo $line >> $filename.new
        fi
        preline=$line
    done
    mv $filename.new $filename	
done

echo "Auto generate strategy success."
