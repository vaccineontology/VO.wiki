We have VO [modules](https://github.com/vaccineontology/VO/tree/master/src/modules) to represent the VO [templates](https://github.com/vaccineontology/VO/tree/master/src/templates) in OWL files form.

The Robot template command is used to convert the templates into the OWL files under the [modules](https://github.com/vaccineontology/VO/tree/master/src/modules) directory.

The commands have been added in the [Makefile](https://github.com/vaccineontology/VO/blob/master/Makefile). To generate the modules, please run following commands.

    make modules

Regenerate the module OWL files if their corresponding templates were updated.

    make -B modules

Regenerate all module OWL files.

Run ROBOT required Java 1.9.