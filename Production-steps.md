# run2_2016v4
Recipe used for production run2_2016v4
```
scram p -n nanoAOD CMSSW CMSSW_9_4_6_patch1
cd nanoAOD/src
cmsenv
git clone --branch run2_2016v4 git@github.com:CPLUOS/nano.git
scram b -j 20

cd nano/nanoAOD/prod
getDatasetInfo

submitCrab.py -p run2_2016MC_NANO.py -n run2_2016v4 -s
submitCrab.py -p run2_2016RD_NANO.py -n run2_2016v4 -s
```
