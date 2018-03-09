### update packages (apt update)
    salt '\*gfxtest\*' pkg.refresh_db
### install / upgrade package
    salt '\*gfxtest-bxt-01\*' pkg.install libvulkan1
### refresh package list from git
    salt-run fileserver.update
### list keys
    salt-key -L 
### delete key
    salt-key -d otc-gfxtest-sklgt2-06.jf.intel.com
### update system to salt spec
    salt '\*machine-name\*' state.highstate
### update the machine fully
    sudo salt '\*byt-07\*' pkg.upgrade 'dist_upgrade=True'
### test connectivity to machine
    salt '\*byt-07\*' test.ping
### execute arbitrary commands on machine (be careful!)
    sudo salt '*gfxtest*-01*' cmd.run ls