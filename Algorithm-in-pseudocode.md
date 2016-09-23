```
========================================
SIMPLE
========================================

if (from zip)
  unzip to a temp folder

if (! from cache)
  validate manifest

copy install_file_list

call install_executable

add installed package to launcher_profiles.json


========================================
WITH DEPENDENCIES AND HTTP
========================================

if (from http)
  if (! in cache)
    download zip to cache
  use cache

if (from zip)
  unzip to a temp folder

if (! from cache)
  validate manifest

for each dependency
  repeat the steps above
  add to dependency tree
  check for circular dependencies

check that a flattened dependency list doesn't have conflicts

for each package
  install dependencies first, depth-first, from the deepest
  copy install_file_list
  call install_executable

add installed packages to launcher_profiles.json
```