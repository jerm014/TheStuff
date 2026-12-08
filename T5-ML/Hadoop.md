# Project: Hadoop
----

## Resources

**As references**:

* [Hadoop FileSystem Shell](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-common/FileSystemShell.html)
* [Hadoop Streaming](https://hadoop.apache.org/docs/stable/hadoop-streaming/HadoopStreaming.html)
## Learning Objectives

At the end of this project, you are expected to be able to explain to anyone, **without the help of Google**:

### General

* What is Hadoop?
* What is HDFS, and how is it different from a local file system?
* How to create, list, upload, read and delete files and directories in HDFS with `hdfs dfs`
* How to work with HDFS from Python
* What is MapReduce? What do the mapper and the reducer each do?
* How to run a MapReduce job written in Python with Hadoop Streaming
## Requirements

### General

* Shell scripts start with `#!/bin/bash` and use the `hdfs` command
* The HDFS client tasks (4 to 6) use Spotify's `snakebite` library, which needs Python 2.7, so their first line is `#!/usr/bin/python2.7`
* The mapper and reducer are run with `python3` and start with `#!/usr/bin/env python3`
* All your files must be executable

## Tasks

The first three scripts in the repo have no task numbers in their names. They are listed here in the order they were committed, and the repo has no file for task 3.

---
### 0. Create directories

Write a script that creates the directory `/holbies/input` in HDFS, creating parent directories as needed.

```
$ cat createdirectories.sh
#!/bin/bash

# Create dirs with hdfs
hdfs dfs -mkdir -p /holbies/input
$ ./createdirectories.sh
$
```

**Repo:**

- GitHub repository: `atlas-hadoop`
- Directory: `hadoop_project`
- File: `createdirectories.sh`


---
### 1. Upload a file

Write a script that uploads the local file `lao.txt` to `/holbies/input` in HDFS.

```
$ cat lao.sh
#!/bin/bash

# Upload lao.txt to hdfs
hdfs dfs -put lao.txt /holbies/input
$ ./lao.sh
$
```

**Repo:**

- GitHub repository: `atlas-hadoop`
- Directory: `hadoop_project`
- File: `lao.sh`


---
### 2. Display a file

Write a script that displays the contents of `/holbies/input/lao.txt` from HDFS.

```
$ cat text.sh
#!/bin/bash

# display lao.txt
hdfs dfs -cat /holbies/input/lao.txt
$ ./text.sh
...
$
```

**Repo:**

- GitHub repository: `atlas-hadoop`
- Directory: `hadoop_project`
- File: `text.sh`


---
### 4. Create directories from Python

Write a function `def createdir(l):` that creates the directories in the list `l` in HDFS:

- Connect with `snakebite.client.Client` to the NameNode on `localhost`, port `9000`
- Create parent directories as needed
- Print the result of each `mkdir`

**Repo:**

- GitHub repository: `atlas-hadoop`
- Directory: `hadoop_project`
- File: `4-createdir.py`


---
### 5. Delete directories from Python

Write a function `def deletedir(l):` that deletes the directories in the list `l` from HDFS:

- Connect with `snakebite.client.Client` to the NameNode on `localhost`, port `9000`
- Delete recursively, working through the list in reverse order so child directories go before their parents
- Print the result of each delete

**Repo:**

- GitHub repository: `atlas-hadoop`
- Directory: `hadoop_project`
- File: `5-deletedir.py`


---
### 6. Download files from Python

Write a function `def download(l):` that copies the HDFS files in the list `l` to the local `/tmp` directory:

- Connect with `snakebite.client.Client` (the repo's solution connects to the host `hadoop3`, port `9000`)
- Skip a file that already exists in `/tmp` and report it
- For each file, print a dictionary with the local `path`, the `result`, any `error`, and the `source_path`

Note: the repo's file uses `os` without importing it.

**Repo:**

- GitHub repository: `atlas-hadoop`
- Directory: `hadoop_project`
- File: `6-download.py`


---
### 7. MapReduce: top 10 salaries

Use Hadoop Streaming to find the ten highest compensations in a salaries file:

1. Upload `salaries.csv` to `/holbies/input/` in HDFS (`task-7_1_put.sh`)
2. Write `mapper.py`: read the CSV from standard input, skip the header row, and for each row print `<id>\t<company>,<compensation>` using the first, second and fifth columns. Skip rows whose compensation is not a whole number.
3. Write `reducer.py`: keep the ten rows with the highest compensation (a heap of size 10 works) and print them from highest to lowest, in the same `<id>\t<company>,<compensation>` format
4. Run the job with `mapred streaming`, shipping both scripts with `-files`, reading `/holbies/input/salaries.csv` and writing to `/holbies/output` (`task-7_2_run.sh`)

```
$ cat task-7_2_run.sh
#!/bin/bash

# The -output flag directs all results to /holbies/output/
mapred streaming \
  -files mapper.py,reducer.py \
  -input /holbies/input/salaries.csv \
  -output /holbies/output \
  -mapper ./mapper.py \
  -reducer ./reducer.py
$ ./task-7_1_put.sh
$ ./task-7_2_run.sh
...
$
```

From the repo's README: the task didn't say how to name the scripts for steps 1 and 2, so the names were chosen to make sense.

**Repo:**

- GitHub repository: `atlas-hadoop`
- Directory: `hadoop_project`
- Files: `task-7_1_put.sh`, `mapper.py`, `reducer.py`, `task-7_2_run.sh`
