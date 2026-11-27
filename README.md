TP2 Hadoop MapReduce

Lab work for the Big Data course at ISI (Université Tunis El Manar). It computes aggregates over a sales log (purchases.txt) with MapReduce, using Python 2 and Hadoop Streaming.

Input data

data/purchases.txt is a tab-separated file with six fields per line:

Date    Time    Store    Item    Cost    Payment
Project structure
TP2_taissir_abdellaoui_2025/
├── code/
│   ├── mapper.py        # emits (store, cost)  [or (item, cost) for Activity 5]
│   ├── reduce.py        # sums values per key
│   ├── reduce_max.py    # keeps the maximum value per key (Activity 6)
│   └── mapreduce.sh     # local pipeline: cat | mapper | sort | reducer
└── data/
    ├── purchases.txt    # source data
    └── result.txt       # local results
Requirements
Cloudera Quickstart VM (single-node Hadoop cluster)
Python 2 at /usr/bin/python
Scripts must start with #!/usr/bin/python and be executable:
chmod +x code/mapper.py code/reduce.py code/reduce_max.py code/mapreduce.sh
Run locally (no Hadoop)

From inside code/:

./mapreduce.sh ../data/purchases.txt ../data/result.txt
cat ../data/result.txt

sort between the Mapper and the Reducer simulates Hadoop's shuffle/sort phase. The Reducer compares each line with the previous one, so identical keys must be adjacent.

Run on Hadoop
Load the data into HDFS:
hadoop fs -mkdir TP2_hadoop_taissir
hadoop fs -put ../data/purchases.txt TP2_hadoop_taissir
hadoop fs -ls TP2_hadoop_taissir
Launch the job from inside code/:
hadoop jar /usr/lib/hadoop-0.20-mapreduce/contrib/streaming/hadoop-streaming-mr1.jar \
  -input TP2_hadoop_taissir \
  -output joboutput \
  -mapper mapper.py \
  -reducer reduce.py \
  -file mapper.py \
  -file reduce.py
Read and save the result:
hadoop fs -cat joboutput/part-00000
hadoop fs -get joboutput/part-00000

The output folder must not exist before a run. Delete it first if needed: hadoop fs -rm -r joboutput.

Activities
Activity	Goal	Mapper emits	Reducer	Output folder
3	Total sales per store (e.g. Buffalo)	store → cost	reduce.py (sum)	joboutput
5	Total sales per product category (Toys, Consumer Electronics)	item → cost	reduce.py (sum)	joboutput_cat
6	Highest sale per store (Reno, Toledo, Chandler)	store → cost	reduce_max.py (max)	joboutput_max

To change between Activity 3 and 5, change the Mapper's print line:

python
print "{0}\t{1}".format(store, cost)   # Activity 3 and 6
print "{0}\t{1}".format(item, cost)    # Activity 5

Pick one value out of a result with grep:

hadoop fs -cat joboutput_max/part-00000 | grep -E "Reno|Toledo|Chandler"
Common errors
Error	Cause	Fix
subprocess failed with code 2	Missing or wrong shebang, or no execute permission	First line #!/usr/bin/python, then chmod +x
Output directory ... already exists	Previous run left the folder	hadoop fs -rm -r <folder>
File ... does not exist, or is not readable	Command run outside code/	cd code, or use -file code/mapper.py
Status
Activities 1, 2, 3 and 5 run successfully on the 5-line sample.
Activity 6 is written but not yet run.
To do: load the full purchases.txt into HDFS and rerun the jobs to get the final values for Buffalo, Toys, Consumer Electronics, Reno, Toledo and Chandler.
Credits

The lab is inspired by the work of Mme Lilia Sfaxi (INSAT) and Mr Amine Maamouri (ISI).
