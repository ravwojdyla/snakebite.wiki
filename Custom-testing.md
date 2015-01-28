### Welcome to the snakebite testing wiki!

1. To run specific test with:
 * allow pdb breakpoint (for debugging - `--pdb`)
 * specific distro (`hdp`)
 * specific python version (`py26`)
 * show stdout (`--nocapture`)

`> python setup.py test --tox-args="-e py26-hdp test/copytolocal_test.py -- --nocapture --pdb"`
