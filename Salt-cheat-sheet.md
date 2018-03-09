# update packages (apt update)
salt '\*gfxtest\*' pkg.refresh_db
# install / upgrade package
salt '\*gfxtest-bxt-01\*' pkg.install libvulkan1


