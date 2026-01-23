# Editing VO using pull request

Start from a local copy of the `master` branch of the VO repository. Make sure your local copy is up-to-date. Make your changes on a new branch. 

When you're ready, push your branch to the VO repository and make a Pull Request (PR) on the GitHub website. The PR will be tested, discussed, adjusted if necessary, then merged. 

Here are the steps with their CLI commands. 

1. `git fetch` make sure your local copy is up-to-date
2. `git checkout master` start on the `master` branch
3. `git checkout -b your-branch-name` create a new branch named for the change you're making
4. make your changes in branch
5. `git status` and `git diff` inspect your changes
7. `git add --update` add all updated files to stage or using `git add your-changed-file` to stage a specific file
8. `git commit -m "Description, issue #123"` commit staged changes with a message; it's good to include an issue number
9. `git push --set-upstream origin your-branch-name` push your commit to GitHub
10. open <https://github.com/vaccineontology/VO> in your browser and click the "Make Pull Request" button
11. It's good to assign a VO developer to review the changes.

When that review is complete, the changes (PR) will be merged to the main branch. 


# VO templates

The Vaccine Ontology (VO) is developed fully in modules using Robot template feature.

VO contains [20 templates](https://github.com/vaccineontology/VO/tree/master/src/templates)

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
The template contains vaccine administering site.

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

14. [vo_RxNorm.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/vo_RxNorm.csv)
The template contains specific annotation relates to RxNorm and RxNorm extension vaccines in VO.

15. [vo_FDA.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/vo_FDA.csv)
The template contains specific annotation relates to FDA vaccines in VO.

16. [vo_USDA.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/vo_USDA.csv)
The template contains specific annotation relates to USDA vaccines in VO.

17. [vo_VAC.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/vo_VAC.csv)
The template contains specific annotation relates to VAC vaccine adjuvants in VO.

18. [vo_VIOLIN.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/vo_VIOLIN.csv)
The template contains specific annotation relates to VIOLIN records.

19. [vo_VAXJO.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/vo_VAXJO.csv)
The template contains specific annotation relates to Vaxjo records in VIOLIN database.

20. [vo_annotationProp.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/vo_annotationProp.csv)
The template contains VO annotation properties

# VO modules
The main vo_edit.owl merges various [modules](https://github.com/vaccineontology/VO/tree/master/src/modules) combined. We have VO [modules](https://github.com/vaccineontology/VO/tree/master/src/modules) to represent the VO [templates](https://github.com/vaccineontology/VO/tree/master/src/templates) in OWL files form. 


### instruction to make VO modules

The Robot template command is used to convert the templates into the OWL files under the [modules](https://github.com/vaccineontology/VO/tree/master/src/modules) directory.

The commands have been added in the [Makefile](https://github.com/vaccineontology/VO/blob/master/Makefile). To generate the modules, please run following commands.

> Regenerate the module OWL files if their corresponding templates were updated.
    
    make modules

> Regenerate all module OWL files.

    make -B modules

> To generate OWL file for one specific template, replace [filename] with the correct name

    robot merge \
     --input src/vo_edit.owl \
     template \
     --template src/templates/[filename].csv \
     --prefix "VO: http://purl.obolibrary.org/obo/VO_" \
     --ontology-iri "http://purl.obolibrary.org/obo/vo/dev/[filename].owl" \
     --output src/modules/[filename].owl

Note: Run ROBOT required Java 1.9.

# VO imports

VO used the import strategy to reuse the terms in the external resources. The [Onofox](https://ontofox.hegroup.org/) is used to import the terms from external ontologies that are stored in the [Ontobee](https://ontobee.org/) server.

[The Ontofox input files](https://github.com/vaccineontology/VO/tree/master/src/Ontofox_input) are used for retrieving the ontology terms from one external ontology.

The [Makefile](https://github.com/vaccineontology/VO/blob/master/Makefile) also included the commands to run Ontofox.

### instruction to make VO imports

> Rerun Ontofox to retrieve the ontology terms if the corresponding ontoFox input files were changed.

    make imports

> Rerun Ontofox to retrieve all the ontology terms from all used external ontologies.

    make -B imports

The generated VO imports will show in [imports](https://github.com/vaccineontology/VO/tree/master/src/imports) as different OWL files.

# VO Term Deprecation

1. Move the row of a term for deprecation from the term template file to [obsolete.csv](https://github.com/vaccineontology/VO/blob/master/src/templates/obsolete.csv)

2. Adjust the term information based on the obsolete template header, removed any information not listed in the obsolete template
  - rename the term label by adding prefix 'obsolete '
  - indicate the term entity type, such as class, Object property, Annotation property, individual, etc.
  - add issue tracker link to the column with header 'term tracker item' if available
  - add 'true' to the column with header 'obsolete' 
  - add one of following deprecation reason to the column with header 'obsolescence reason' 
    - [failed exploratory term](https://ontobee.org/ontology/IAO?iri=http://purl.obolibrary.org/obo/IAO_0000103)
    - [placeholder removed](https://ontobee.org/ontology/IAO?iri=http://purl.obolibrary.org/obo/IAO_0000226)
    - [term imported](https://ontobee.org/ontology/IAO?iri=http://purl.obolibrary.org/obo/IAO_0000228)
    - [term split](https://ontobee.org/ontology/IAO?iri=http://purl.obolibrary.org/obo/IAO_0000229)
    - [terms merged](https://ontobee.org/ontology/IAO?iri=http://purl.obolibrary.org/obo/IAO_0000227)
    - [out of scope](https://ontobee.org/ontology/IAO?iri=http://purl.obolibrary.org/obo/OMO_0001000)
  - provide the replacement term ID(s) in the column with header 'replacement term' if deprecated term is replaced by an imported term, merged to another term, or split to more than one terms

3. Regenerate the obsolete module from the template
   <p><b>Note:</b> If you edit the obsolete.csv using Excel, it will save the obsolete value to 'TRUE' that cannot be converted correctly to boolean value true in OWL file using ROBOT. You need to open the file in a text editor and replace 'TRUE' to 'true' for making correct owl:deprecated value 'true'. Otherwise, it will show value 'false'. </p>


