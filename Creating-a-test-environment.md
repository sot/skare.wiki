- Get the `skare` repository
```
cd ~/git
git clone git@github.com:sot/skare.git
cd skare
```

- Ssh to `unagi`.  It is required to build this environment on a CentOS-5 machine in order to create a faithful test environment.
```
ssh unagi
```

- Do the initial install to /path/to/my/ska_test
```
cd ~/git/skare
set prefix=/path/to/my/ska_test  # csh
prefix=/path/to/my/ska_test      # bash

./configure --prefix=$prefix
make python_64
```
This can take a little while, so find something else to do for a half hour or hour.  It might happen that some part of the install fails, if so contact Jean or Tom.

- Make some links(doesn't need to be on `unagi` any more)
```
cd $prefix/arch
ln -s x86_64-linux_CentOS-5 x86_64-linux_CentOS-6

cd $prefix
mkdir data
cd data
ln -s /proj/sot/ska/data/eng_archive ./
ln -s /proj/sot/ska/data/kadi ./
ln -s /proj/sot/ska/data/cmd_states ./
```

- Install `mica` package
```
source $prefix/bin/ska_envs.csh
cd ~/git
git clone git@github.com:sot/mica.git
cd mica
python setup.py install
```

- Initial test on your machine
```
which ipython  # should start with $prefix
ipython --pylab

from Ska.engarchive import fetch
dat = fetch.Msid('tephin', '2015:001', stat='5min')
dat.plot()

from kadi import events
print(events.safe_suns.all())

from Chandra.cmd_states import fetch_states
states = fetch_states('2011:100', '2011:101', vals=['obsid', 'simpos'])
states[['datestart', 'datestop', 'obsid', 'simpos']]
```
If these all give sensible results then things are looking good.  The last `cmd_states` test might produce an annoying looking warning the first time you run it.

