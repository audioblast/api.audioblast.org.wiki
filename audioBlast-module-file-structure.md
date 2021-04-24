# Introduction
AudioBLAST! module files provide the core functionality of the audioBLAST! service by specifying how data is ingested, and how it should be served through the API. There are different kinds of modules:

## Source modules
Source modules inform the audioBLAST! service of the presence of external data, and how it should be ingested. These modules consist of a single file, `module.php` within a uniquely named module folder (the module folder name must match the machine name of the module, and the of the `X_info()` function of `module.php`.