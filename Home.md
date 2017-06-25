# Welcome to the what-a-mess-in-my-digital-libraries wiki!

## Running a test case
Once **whamdil** is installed you can run a test case which is available in the subdirectory  `tests/test_cases/` of the install directory. Change to this directory:
```
$> cd test/test_cases
$> ls -l
-rw-rw-r--. 1 flaudanum flaudanum 1444 18 juin  01:58 gen_path01.sh
-rw-rw-r--. 1 flaudanum flaudanum 1197 18 juin  22:55 gen_path02.sh
```
Create the test case directories with the scripts `gen_path01.sh` and `gen_path02.sh`
```
$> bash gen_path01.sh
$> bash gen_path02.sh
```
The content of the directory is now:
```
-rw-rw-r--. 1 flaudanum flaudanum 1444 18 juin  01:58 gen_path01.sh
-rw-rw-r--. 1 flaudanum flaudanum 1197 18 juin  22:55 gen_path02.sh
-rw-rw-r--. 1 flaudanum flaudanum  460 25 juin  11:08 md5_path01.txt
drwxrwxr-x. 4 flaudanum flaudanum 4096 25 juin  11:08 path01
drwxrwxr-x. 4 flaudanum flaudanum 4096 25 juin  11:08 path02
```
Directories `path01` and `path02` were created. Do not care about the file `md5_path01.txt` it is created by `gen_path01.sh` when called in the context of unit testing.

Now run `whamdil`. If you added the directory `scripts/` to your `PATH`, then run the command:
```
$> whamdil path01/ path02/
```
else
```
$> ../../scripts/whamdil path01/ path02/
```
`path01` is the directory of reference and `path02` is the directory that is compared to `path01`.

The content of the directory is now:
```
-rw-rw-r--. 1 flaudanum flaudanum 1444 18 juin  01:58 gen_path01.sh
-rw-rw-r--. 1 flaudanum flaudanum 1197 18 juin  22:55 gen_path02.sh
-rw-rw-r--. 1 flaudanum flaudanum  460 25 juin  11:08 md5_path01.txt
drwxrwxr-x. 4 flaudanum flaudanum 4096 25 juin  11:08 path01
drwxrwxr-x. 4 flaudanum flaudanum 4096 25 juin  11:08 path02
-rw-rw-r--. 1 flaudanum flaudanum  986 18 juin  23:21 whamdil.log
-rw-rw-r--. 1 flaudanum flaudanum 1105 18 juin  23:21 whamdil.sh
```
The file `whamdil.log` provides a description of the comparison of directories. You can read its content [HERE](whamdil.log.md). These '*corrective*' actions intend to make the compared directory identical to the reference one and also provide information about redundant files in the reference directory.  
The file `whamdil.sh` provides shell commands associated to the '*corrective*' actions described in `whamdil.log`. You can read its content [HERE](whamdil.sh.md). You can directly run the full script:
```
$> bash whamdil.sh
```
but it is nevertheless recommended to verify that the commands proposed in this script are conform to your needs.