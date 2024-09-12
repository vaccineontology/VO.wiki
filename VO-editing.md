# VO templates

The Vaccine Ontology (VO) is developed fully in modules using Robot template feature.

VO contains [16 templates](https://github.com/vaccineontology/VO/tree/master/src/templates)

1. [data_item.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/data_item.csv)
This template includes objects related to vaccination parameters, host characteristics, experimental measurements, and various vaccine-related data points.

2. [gene.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/gene.csv)
The template contains vaccine related gene.

3. [individuals.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/individuals.csv)
The template contains individuals related to vaccines, including drug brand name, company, drug package, etc. and their annotations.

4. [obsolete.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/obsolete.csv)
The template contains all obsolete terms.

5. [other.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/other.csv)
The template contains terms related to vaccines, including contraindications, vaccine functions, roles, materials, organisms, and study design variables.

6. [process.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/process.csv)
This template contains concepts related to vaccine assays, immunization types, immune response profiles, vaccine trials, preparation methods, and vaccine-induced responses.

7. [protein.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/protein.csv)
The template contains vaccine related protein.

8. [site.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/site.csv)
The template contains vaccine immunization site.

9. [vaccine.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/vaccine.csv)
The template contains all vaccine terms and their subClasses with their annotations.

10. [vaccine_adjuvant.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/vaccine_adjuvant.csv)
The template contains all vaccine adjuvant terms and their subClasses with their annotations.

11. [vo_objectProp.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/vo_objectProp.csv)
The template contains all vaccine object properties.

12. [vaccine_component.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/vaccine_component.csv)
The template contains all vaccine component.

13. [vo_CVX_code.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/vo_CVX_code.csv)
The template contains specific annotation relates to CVX code terms in VO.

14. [vo_FDA.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/vo_FDA.csv)
The template contains specific annotation relates to FDA terms in VO.

15. [vo_RxNorm.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/vo_RxNorm.csv)
The template contains specific annotation relates to RxNorm terms in VO.

16. [vo_annotationProp.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/vo_annotationProp.csv)
The template contains VO annotation properties

# VO modules
The main VO.owl merges various [modules](https://github.com/vaccineontology/VO/tree/master/src/modules) combined. We have VO [modules](https://github.com/vaccineontology/VO/tree/master/src/modules) to represent the VO [templates](https://github.com/vaccineontology/VO/tree/master/src/templates) in OWL files form. 


### instruction to make VO modules

The Robot template command is used to convert the templates into the OWL files under the [modules](https://github.com/vaccineontology/VO/tree/master/src/modules) directory.

The commands have been added in the [Makefile](https://github.com/vaccineontology/VO/blob/master/Makefile). To generate the modules, please run following commands.

> Regenerate the module OWL files if their corresponding templates were updated.
    
    make modules

> Regenerate all module OWL files.

    make -B modules

> To generate OWL file for one specific template, replace [filename] with the correct name

    robot merge \
     --input src/VO.owl \
     template \
     --template src/templates/[filename].csv \
     --prefix "VO: http://purl.obolibrary.org/obo/VO_" \
     --ontology-iri "http://purl.obolibrary.org/obo/vo/dev/[filename].owl" \
     --output src/modules/[filename].owl

Note: Run ROBOT required Java 1.9.

## VO imports

VO used the import strategy to reuse the terms in the external resources. The [Onofox](https://ontofox.hegroup.org/) is used to import the terms from external ontologies that are stored in the [Ontobee](https://ontobee.org/) server.

[The Ontofox input files](https://github.com/vaccineontology/VO/tree/master/src/Ontofox_input) are used for retrieving the ontology terms from one external ontology.

The [Makefile](https://github.com/vaccineontology/VO/blob/master/Makefile) also included the commands to run Ontofox.

### instruction to make VO imports

> Rerun Ontofox to retrieve the ontology terms if the corresponding ontoFox input files were changed.

    make imports

> Rerun Ontofox to retrieve all the ontology terms from all used external ontologies.

    make -B imports

The generated VO imports will show in [imports](https://github.com/vaccineontology/VO/tree/master/src/imports) as different OWL files.