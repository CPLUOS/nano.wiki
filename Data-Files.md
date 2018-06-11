### Files Required for analysis 

Rochester

- rcdata.2016.v3                                                
https://twiki.cern.ch/twiki/bin/viewauth/CMS/RochcorMuon 
- Rochester for 2017 can also be found here <- currently only for Run {b-f}

BtagSF

- CSVv2Moriond17_B_H.csv
https://twiki.cern.ch/twiki/bin/viewauth/CMS/BtagRecommendation80XReReco#Supported_Algorithms_and_Operati

Lumi mask

- Cert_271036-284044_13TeV_PromptReco_Collisions16_JSON.txt                                                      
https://cms-service-dqm.web.cern.ch/cms-service-dqm/CAF/certification/Collisions16/13TeV/Final/Cert_271036-284044_13TeV_PromptReco_Collisions16_JSON.txt

### To Obtain these files 

wget https://github.com/CPLUOS/nanoData/archive/master.zip   
unzip master.zip                
cp -rf nanoData-master/* $CMSSW_BASE/src/nano/analysis/data/
