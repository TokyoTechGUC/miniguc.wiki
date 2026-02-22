# 🖥️ Useful Scripts
## Weather data download
```
#!/bin/bash

wget https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/ -O temp0.txt
test=$(cat temp0.txt | grep -i "gfs\." | awk -F'[><]' '{print $3}'| tail -n 1)
echo $test > download-log.txt
wget https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/$test -O temp0.txt
test=$(cat temp0.txt | grep -i 'href'| awk -F'[><]' '{print $3}'| tail -n 1 | xargs -I{} echo https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/${test}{}atmos/)
wget ${test} -O temp0.txt
cat temp0.txt | grep -i '\.pgrb2\.0p25' | grep -v 'idx' | grep -v '\.anl'| awk '!((NR+2)%3)' | sed -n -e '1,33p' | awk -F'[><]' '{print $3}' | xargs -I{} wget ${test}{}
```

## SSH Tunnel into Jupyter Notebook of the Server
Suppose you open the jupyter at port 8080 in the server configured as `miniguc` in your ssh configuration, and you want to map it to the same port in your machine, you can run:
```
#!/bin/sh
ssh -NL 8080:localhost:8080 miniguc
```
Then, the jupyter notebook should be accessible from `localhost:8080`.

## Mount File System from Server to Your Local Machine
We can use SSH tunneling and `sshfs` the file system. Suppose you have a server configured as `guc@1.2.3.4`, and you want to mount it to your home directory (`~/miniguc`), you can run
```
#!/bin/sh
ssh -fNL 4567:localhost:22 guc@1.2.3.4
sshfs -p 4567 guc@127.0.0.1:/home/guc /home/miniguc
```
This is useful when you want to modify some files with your local IDE (VScode, vim, etc.)
