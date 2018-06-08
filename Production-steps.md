# run2_2016v5
```
scram p -n nanoAOD CMSSW CMSSW_9_4_6_patch1
cd nanoAOD/src
cmsenv
git-cms-init -q
git cms-merge-topic cms-nanoAOD:master
git checkout -b nanoAOD cms-nanoAOD/master
git clone https://github.com/cms-nanoAOD/nanoAOD-tools.git PhysicsTools/NanoAODTools

git clone git@github.com:CPLUOS/nano.git 
scram b -j 20

wget https://github.com/cms-jet/JECDatabase/raw/master/SQLiteFiles/Summer16_07Aug2017All_V10_DATA.db -P nano/nanoAOD/data/jec/
wget https://github.com/cms-jet/JECDatabase/raw/master/SQLiteFiles/Summer16_07Aug2017_V10_MC.db -P nano/nanoAOD/data/jec/

cd nano/nanoAOD/prod
getDatasetInfo

submitCrab.py -p run2_2016MC_NANO.py -n run2_2016v5 -s
submitCrab.py -p run2_2016RD_NANO.py -n run2_2016v5 -s
```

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
