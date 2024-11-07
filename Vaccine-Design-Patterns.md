Vaccine Design Pattern

## Vaccine by disease/health
- allergy vaccine
  - EquivalentTo<br>
    `‘vaccine’ and (’immunizes against disease’ some ‘allergic disease’)`
    <p>(note: check if the relation and the disease term are in VO)
  - SubClassOf
  - Annotation
- Alzheimer vaccine
- cancer vaccine
- contraceptive vaccine
- marker vaccine
- profertility vaccine

## Vaccine by vaccine function
- prophylactic vaccine
- therapeutic vaccine

## Vaccine against pathogen
- bacterial vaccine](https://github.com/e4ong1031/VO/wiki/bacterial-vaccine)
  - EquivalentTo<br>
    `‘vaccine’ and (’immunizes against pathogen’ some ‘Bacteria’)`
  - SubClassOf
  - Annotation
- fungal vaccine](https://github.com/e4ong1031/VO/wiki/fungal-vaccine)
  - EquivalentTo<br>
    `‘vaccine’ and (’immunizes against pathogen’ some ‘Fungi’)`
  - SubClassOf
  - Annotation
- protozoan vaccine
  - EquivalentTo<br>
  - SubClassOf<br>
    `‘vaccine’`<br>
    `‘immunizes against pathogen‘ some ‘Eukaryota’`
  - Annotation
- viral vaccine
  - EquivalentTo<br>
    `‘vaccine’ and (’immunizes against pathogen’ some ‘Viruses’)`
  - SubClassOf
  - Annotation

## Vaccine by vaccine platform
- conjugate vaccine
  - EquivalentTo
  - SubClassOf<br>
    `‘vaccine’`<br>
    `‘has role‘ some ‘conjugate vaccine role’`
  - Annotation
- DNA vaccine
  - EquivalentTo<br>
    `‘vaccine’ and (’has role’ some ‘DNA vaccine role’)`
  - SubClassOf
  - Annotation
- edible vaccine
  - EquivalentTo<br>
    `‘vaccine’ and (’has quality’ some ‘edible’)`
  - SubClassOf<br>
    `‘vaccine’`<br>
    `’has quality’ some ‘edible’`
  - Annotation
- inactivated vaccine
  - EquivalentTo<br>
    `‘vaccine’ and (’has quality’ some ‘vaccine organism inactivated’)`
  - SubClassOf<br>
    `‘vaccine’`<br>
    `’has quality’ some ‘vaccine organism inactivated’`
  - Annotation
- live attenuated vaccine
- live virulent vaccine
  - EquivalentTo<br>
    `‘vaccine’ and (’has quality’ some ‘vaccine organism virulent’)`
  - SubClassOf
  - Annotation
- recombinant vector vaccine
  - EquivalentTo<br>
    `’has role’ some ‘recombinant vector vaccine role’`
  - SubClassOf<br>
    `‘vaccine’`<br>
    `’has part’ some ‘recombinant vaccine vector’`
  - Annotation
- RNA vaccine
  - EquivalentTo<br>
    `’has role’ some ‘RNA vaccine role’`
  - SubClassOf<br>
    `‘vaccine’`
  - Annotation
- subunit vaccine
  - EquivalentTo<br>
    `’has role’ some ‘subunit vaccine role’`
  - SubClassOf<br>
    `‘vaccine’`
  - Annotation
- toxoid vaccine
  - EquivalentTo<br>
    `’has role’ some ‘toxoid vaccine role’`
  - SubClassOf<br>
    `‘vaccine’`
  - Annotation
- whole organism vaccine
  - EquivalentTo
  - SubClassOf<br>
    `‘vaccine’`<br>
    `’has role’ some ‘whole organism vaccine role’`
  - Annotation

## Vaccine contains multiple vaccines
- cocktail vaccine
  - EquivalentTo
  - SubClassOf<br>
    `‘vaccine’`
  - Annotation
- combination vaccine
  - EquivalentTo
  - SubClassOf<br>
    `‘vaccine’`<br>
    `immunizes against pathogen' min 2 ‘organism’
  - Annotation
- prime-boost vaccine
  - EquivalentTo
  - SubClassOf<br>
    `‘vaccine’`
  - Annotation

## Vaccine by recipient
- veterinary vaccine
- human vaccine
