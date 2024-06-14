We have some basic scripts for setting up minimal work. 


` # get the larsoft version of the env`

 `source /cvmfs/larsoft.opensciencegrid.org/spack-packages/setup-env.sh`

 `# gives you access to root and cmake `

 `# get the packages you need to run this`

 `echo "root"`

 `spack load root@6.28.12`

 `echo "cmake"`

 `spack load cmake@3.27.7`

 `echo "gcc"`

 `spack load gcc@12.2.0%gcc@11.4.1`

 `echo "fife-utils"`

 `spack load fife-utils@3.7.0`

 `echo "metacat"`

 `spack load metacat@4.0.0`

 `echo "rucio-clients"`

 `spack load rucio-clients@33.3.0`

 `echo "sam-web-client"`

 `spack load sam-web-client@3.4%gcc@12.2.0 `

 `echo "r-m-dd may be redundant"`

 `spack load r-m-dd-config@1.0 experiment=dune`


 `export METACAT_SERVER_URL=https://metacat.fnal.gov:9443/dune_meta_prod/app`

 `export METACAT_AUTH_SERVER_URL=https://metacat.fnal.gov:8143/auth/dune`

