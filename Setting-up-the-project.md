The dev setup has been tested on Mac OS and Linux. The production setup only works on Linux for now.

### Development setup
```bash
git clone git://github.com/erasaur/pnu.git
cd pnu
source setup_dev.sh # for local testing (tested on Mac OS and Linux)
source setup_prod.sh # for production deployment (only Linux supported as of now)
```

### Running and monitoring
```bash
./run.sh # run the app
./check_status.sh # see whether redis and main app are running
./kill_all.sh # shut down redis and main app
./tail.sh # tail app logs
./restart.sh # does a git pull --rebase and restarts redis and the python portion of the project
```